# Repo 拆分迁移说明（server / client）

## 1. 目标

将当前工程拆分为两个独立仓库，避免医生端、运维端、服务端在同一仓库长期耦合，支持独立发布与版本管理。

## 2. 已完成拆分结果

1. 服务端仓库：`../myopia-server`
2. 客户端仓库：`../myopia-client`
3. 当前仓库保留基线标签：`split-base-2026-03-22`

## 3. 目录职责边界

### 3.1 myopia-server（服务端）

- `backend/`：API、鉴权、数据访问、模型推理
- `apps/server/`：服务端入口封装
- `apps/shared/`：共享 CLI/参数
- `run_server.py`、`launcher_server.py`：服务端运行入口
- `deploy/`：部署模板（systemd/docker/env）

### 3.2 myopia-client（客户端）

- `doctor_app/`：医生端 UI
- `ops_console/`：运维端 Dashboard UI
- `apps/doctor/`、`apps/ops/`：客户端入口封装
- `apps/shared/`：共享 CLI/参数
- `run_doctor.py`、`run_ops.py`：客户端运行入口

## 4. 运行关系（目标态）

1. Doctor/Ops 仅调用 Server API，不直连数据库。
2. 数据库仅由 Server 访问（统一鉴权、审计、事务）。
3. 运维动作（用户管理、表管理、任务触发）通过 Server 的 `/ops` 域 API 执行。

## 5. 推荐开发流程

1. 服务端开发：在 `myopia-server` 完成接口与模型改动，先本地跑 `backend/scripts/*check*`。
2. 客户端开发：在 `myopia-client` 对接稳定 API，不直接访问 DB。
3. 联调顺序：
- 先启动 `myopia-server`
- 再启动 `myopia-client` 的 doctor/ops
4. 版本协同：用 API 版本号或 `X-Server-Version` 约束前后兼容窗口。

## 6. 首次发布建议

1. 先发布 `myopia-server`（稳定 API 与数据迁移）。
2. 再发布 `myopia-client`（Doctor/Ops UI）。
3. 通过回归清单验证：
- 登录与鉴权（401/403）
- 跨患者访问保护（400/403）
- 预测与就诊全流程
- ops 监控与导出接口

## 7. 回滚策略

1. 服务端回滚优先使用镜像/包版本回退，不回退数据库结构到不兼容版本。
2. 客户端可独立回滚，不影响数据库状态。
3. 若需应急联调，可回到当前仓库标签：`split-base-2026-03-22`。

## 8. 旧仓库后续建议

1. 当前仓库转为“迁移中控仓库”或归档仓库。
2. 后续新功能仅在 `myopia-server` 与 `myopia-client` 两仓开发。
3. 旧仓库仅保留迁移说明与历史文档，避免并行开发导致分叉。
