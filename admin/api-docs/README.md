# Hi168 API 文档站（本地离线 Scalar）

山东工程职业技术大学 · Hi168 API 文档的**完全离线**静态站点。最终由 `nexus-docs` 通过
`/help/admin/api-docs/` 对外提供。

## 目录内容

| 文件 | 作用 | 当前大小（gzip） |
|---|---|---|
| `index.html` | 文档页面：顶部统计栏（路由数 / 服务数 / 生成时间）+ 错误提示 + Scalar 挂载 | 19.5 KB（6.2 KB） |
| `scalar.js` | **已 vendor** 的 Scalar API Reference 独立浏览器包（v1.87.0，单文件，含样式） | 4.84 MB（1.40 MB） |
| `openapi.json` | 文档数据（**由主构建流程生成并覆盖**；当前约 8.7 MB，已补全 response/security/requestBody） | ~8.7 MB（~1 MB gzip） |

- Scalar bundle 来源：`https://cdn.jsdelivr.net/npm/@scalar/api-reference`（2026-12-06 下载，v1.87.0）
- `scalar.js` sha256：`3741576b93012c57dea6454651bd9f008ef015ff1ffa899d25c86060898b5502`
- 页面**不引用任何外部网络资源**：无 CDN、无 Web Font、无遥测（`telemetry: false`）、
  无 AI/MCP 外链调用；Scalar 使用系统字体栈。

> `openapi.json` 由主构建流程生成并覆盖。若其中 `info.version` 仍是 `0.0.0-sample`
> （且只有 4 条示例路由），说明真实文档尚未生成，**交付前必须替换**。
> 若已有真实文档（当前约 3599 条操作、版本形如 `2026-12-06`），则无需再手工处理。

## 离线部署方式

把本目录（`site/`）中的**全部文件**原样放入 `nexus-docs` 的 `admin/api-docs/` 目录：

```
<nexus-docs 静态根>/
└── admin/
    └── api-docs/
        ├── index.html
        ├── scalar.js
        └── openapi.json
```

部署后访问：

```
http://<入口地址>/help/admin/api-docs/
```

要求：

1. **必须以 `/help/admin/api-docs/`（带结尾斜杠）访问**。页面用相对路径
   `./openapi.json` / `./scalar.js`，若省略结尾斜杠，浏览器会把资源解析到
   `/help/admin/openapi.json` 等错误位置。若 Web 服务器未自动补斜杠，请配置 301 跳转。
2. 确保 `.js` 以 `application/javascript`、`.json` 以 `application/json` 返回，
   且反向代理/网关**不要拦截或改写** `api-docs/openapi.json`（不要把它当成 API 路由）。
3. 建议开启 gzip / brotli：`scalar.js` 压缩后约 1.4 MB。
4. 该页面是纯静态页面，不需要后端接口，也不依赖 `/api`；可直接由 Nginx/nexus-docs 静态托管。

## 更新 openapi.json

1. 由主构建流程生成新的 OpenAPI 3.x 文档，**覆盖** `api-docs/openapi.json`。
2. 文件名、路径不要变（页面固定读取 ./openapi.json）。
3. 建议在 `info` 中带上以下扩展字段（有则优先展示，无则自动统计）：
   - `x-route-count` / `x-total-routes`：路由总数（path + method）
   - `x-service-count` / `x-services`：服务数
   - `x-generated-at`：生成时间（ISO 8601）
4. 自动统计口径（无扩展字段时）：
   - 路由数 = `paths` 中 GET/POST/PUT/PATCH/DELETE/HEAD/OPTIONS/TRACE 操作总数
   - 服务数 = 所有操作的 `tags` 去重数；无 tag 时按路径首段分组
   - 生成时间 = `info.x-generated-at` → 文件的 `Last-Modified` 响应头 → 页面显示 `—`
5. 更新后本地校验：

```bash
python3 -m json.tool api-docs.json >/dev/null   # 或 openapi.json
cd site && python3 -m http.server 8787
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8787/index.html
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8787/openapi.json
```

> 注意：替换 `openapi.json` 时**不要改动** `index.html` 与 `scalar.js`。

## 本地验证（已执行）

- `python3 -m http.server 8787` 下 `index.html` / `scalar.js` / `openapi.json` 均 200。
- 浏览器实测：Scalar v1.87.0 正常渲染，中文界面（`localization.locale = zh-CN`）。
  - 示例文档：顶部统计 `路由 4 / 服务 3 / 2026-12-06 00:00`。
  - 真实文档（约 8.7 MB，已补全 response/security/requestBody）：顶部统计 `路由 3599 / 服务 9`，生成时间取文件 `Last-Modified`，
    侧边栏 9 个服务 tag 默认折叠，首个 tag（hub）内容正常展示。
- 网络捕获：仅 4 个同源请求（页面、`openapi.json` ×2、`scalar.js`），**无任何外部请求**。
- 错误场景：临时移除 `openapi.json` 后页面显示中文友好错误（HTTP 404），
  并提供「重新加载 / 复制地址」按钮；恢复文件后正常加载。
- 外链扫描：`index.html` 中无 `http(s)://`；`scalar.js` 中无 `cdn.jsdelivr` /
  `fonts.googleapis` / 遥测域名引用。

## 已知限制

1. **`openapi.json` 会被请求两次**：一次用于顶部统计与错误校验，一次由 Scalar 自身加载。
   文档为本地文件，开销可忽略；如需只请求一次，可改为内联 `content` 方案。
2. **仍需本地 HTTP 服务**：直接双击 `index.html`（`file://`）时，浏览器通常禁止
   `fetch` 本地 JSON，页面会显示错误提示；必须经 Nginx/nexus-docs 等 HTTP 服务访问。
3. **“测试请求 / 客户端代码”功能**：Scalar 会按 `openapi.json` 的 `servers` 发起请求。
   建议 `servers` 使用相对地址（如 `/`）或本环境入口地址；页面自身不主动调用任何接口。
   若完全不允许在线调试，可在 `index.html` 的 `scalarConfiguration()` 中加
   `hideTestRequestButton: true`。
4. **`由 Scalar 提供支持` 是普通超链接**（指向 scalar.com），不会自动加载外部资源；
   不点击即不产生网络请求。
5. 页面设置 `noindex, nofollow`，不会被搜索引擎收录。
6. `scalar.js` 为单文件大包（4.84 MB），请务必开启压缩并配置合理的静态缓存。
7. 未启用 Service Worker / PWA；“离线”指页面运行时不依赖外部网络，而非可断网安装。
8. **大型文档首屏较慢**：当前真实文档约 3599 条操作 / 8.7 MB，首次渲染约 8–20 秒
   （顶部统计在 JSON 拉取后立即显示，Scalar 内容随后挂载）。页面默认**折叠所有 tag**
   （`defaultOpenFirstTag: false`）以减少首屏渲染量；通过带 `#tag/.../GET/...` 的深链
   直接打开时，Scalar 需要额外布局，耗时可能更长，属已知表现。
