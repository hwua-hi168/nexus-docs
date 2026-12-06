# 更新日志 · CHANGELOG

本页汇总 **平台功能更新** 与 **山东工程职业技术大学校内独立部署** 的变更记录。

> 平台前端完整更新日志以仓库 `nexus-web/CHANGELOG.md` 为准；本页摘录最近条目，并补充校内独立部署的运维变更。

---

## 一、校内独立部署变更（山东工程职业技术大学）

### 2026-12-06

- **帮助中心文档重组（按模块与角色）**：不再单列「学校新增功能」，把新能力并入已有模块 —— 课堂签到、在线判题、我的证书并入[在线学习](./docs/online-learning.md)（学生视角）；考试与成绩分析、班级签到、证书颁发、OJ 题目管理并入[教学管理](./docs/teaching-management.md)（教师/教务视角）；社区广场、积分、举报与互动通知并入[社区交流](./docs/community.md)；新增[消息中心](./docs/chat.md)；校内充值与 VIP 余额支付并入[平台与个人设置](./docs/platform-settings.md) 费用中心；余额构成与扣减顺序同步到[附录](./docs/appendix.md)。首页与文档导航新增「按角色导航」。
- **对象存储（MinIO）**：平台文件上传/下载后端确认可用。`oss_configs.s3.endpoint` 统一为集群内可达地址 `http://10.10.10.64:9000`（不再依赖可变的学校上联地址）；停用对 MinIO 无意义的 Ceph 流量对账（`traffic_sync_enabled=false`）。图片上传经 `POST /api/v2/upload/image` 落入桶 `nexus-uploads`，读取经 `/api/v2/uploads/*` 返回 200。
- **数据库备份**：新增每日 03:00（Asia/Shanghai）`pg_dump` 定时任务 `pg-backup-nightly`，输出到 104 NFS（PVC `pg-backup-nfs`，底层 `/srv/nfs/ai-course/`），保留 7 天；已完成一次手动备份与临时库恢复演练（850 张表、关键行数一致）。
- **网关跨域（CORS）**：设置 `NEXUS_CORS_ORIGINS`，包含校内入口 `http://192.168.3.56`、内部入口 `http://10.10.10.59` 及预留域名 `http://shandong1.hi168.com`。
- **交付清单页重生成**：重建 `/courseware/lesson/24452`（去除「硬件配置建议」与全部价格，交付状态统一为「已在线」）与 `/courseware/lesson/24623`（去除「待补 / 同步中」陈旧状态，统一为「满足」）。

### 2026-12-05

- 完成从源主机到新 PVE 的迁移（用户入口 `192.168.3.56` 不变），K8s（Talos）与 CNPG 数据库恢复、业务服务上线。
- 非 Oracle 课程下线（仅隐藏，`course_state='offline'`），保留 Oracle 核心课程；无视频壳课跳转到交付清单页。
- 关闭微信登录；移除桌面「迁移通知」、右下角企微悬浮按钮；移除登录/使用中的实名提醒与非实名限制。

### 2026-12-04

- 校内本地镜像仓库 `10.10.10.64:5000` 上线，业务与系统镜像全部本地化，摆脱对外部公网镜像仓库的依赖。
- 外部服务 Key 与敏感配置清理（LLM / S3 / 支付 / 短信 / 微信等）；用户实名 PII 清理与冗余账号清理。

---

## 二、平台功能更新（摘自 nexus-web/CHANGELOG.md）

### [1.4.4] - 2026-05-27 — 拓扑终端独立窗口

- **每设备独立窗口**：拓扑终端从共享多 Tab 窗口改为每个设备独立窗口（`term-{nodeId}`），避免两个窗口同时连接同一设备导致 console 抢占失败。
- **批量打开终端**：`onSwitchAllCLI` 同步改为独立窗口模式。
- **VNC 加载文案**：修复 VNC 加载状态三元表达式两个分支使用同一 i18n key 的 bug。

### [1.4.3] - 2026-05-17 — 网络模式配置

- **网络模式下拉**：应用详情、应用创建、模板编辑页面新增「网络模式」下拉选项（eBPF NAT / Bridge 直通），仅设备（免模板）类型时显示。

### [1.4.2] - 2026-05-13 — 通知修复 & WebSocket 重连优化

- **notification.close 不存在**：ant-design-vue v4 无 `notification.close()`，全部改为 `notification.destroy()`，修复 5 个文件 6 处调用。
- **WebSocket 无限重连**：连接失败后最多 5 次重试 + 指数退避（3s→6s→…→30s），连接成功后重置计数。

> 更早版本与完整明细见仓库 `nexus-web/CHANGELOG.md`。
