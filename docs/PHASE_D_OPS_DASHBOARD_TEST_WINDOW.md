# Phase D：Ops Dashboard（测试窗口）说明

## 1. 目标

- 在不引入 Electron 的前提下，先通过 Web 测试窗口完成运维后台能力验证。
- 路径：`/ops/dashboard`
- 入口合并：`/ops/launcher` 作为兼容别名，自动跳转到 `/ops/dashboard`
- `ops_console/boot.*` 已下线，避免双入口维护

## 2. 当前能力

- 左侧导航式运维界面（Dashboard 总览 / 用户管理 / Server 启停 / 数据库表查看 / 审计中心）。
- Dashboard 总览：
  - 后端状态、进程控制模式、用户统计、表统计、审计统计
  - `GET /v1/ops/health`
- Server 启停（可选能力）：
  - `GET /_launcher/status`
  - `POST /_launcher/start-backend`
  - `POST /_launcher/stop-backend`
  - 说明：仅在 `run_ops.py --allow-process-control` 时可执行启停；默认托管模式为只读状态
- 用户管理：
  - `GET /v1/ops/users`
  - `POST /v1/ops/users`
  - `PATCH /v1/ops/users/{id}`
  - `POST /v1/ops/users/{id}/activate`
  - `POST /v1/ops/users/{id}/deactivate`
  - `POST /v1/ops/users/{id}/reset-password`
- 审计中心：
  - `GET /v1/ops/audit-logs`
- 数据库可视化（白名单只读）：
  - `GET /v1/ops/db/tables`
  - `GET /v1/ops/db/tables/{table}/schema`
  - `GET /v1/ops/db/tables/{table}/rows`

## 3. 角色约束

- 仅 `ops` / `admin` 可访问 `/v1/ops/*`
- `ops` 仅能管理 `doctor/operator` 用户，不可提升/修改 `admin`
- 所有运维关键动作记录到 `audit_logs`

## 4. 使用方式

1. 初始化管理员（首次部署）：
   - `cd backend && . .venv/bin/activate`
   - `python scripts/bootstrap_admin.py --username admin --password 'ChangeMe123!' --display-name 'System Admin'`
2. 启动后端：
   - `python run_server.py --host 127.0.0.1 --port 8000`
3. 启动运维端：
   - `python run_ops.py --host 127.0.0.1 --port 8788 --backend-host 127.0.0.1 --backend-port 8000`
4. 打开测试窗口：
   - `http://127.0.0.1:8788/ops/dashboard`
5. 使用 `ops/admin` 账号登录后进行联调。

## 5. 到 Electron 的迁移路径

- 保持 `dashboard.js` 的 API 调用层不变。
- 后续仅将页面容器从浏览器切换为 Electron `BrowserWindow`。
- 登录态存储可从 `localStorage` 迁移到 `keytar`（通过 preload/IPC）。 
