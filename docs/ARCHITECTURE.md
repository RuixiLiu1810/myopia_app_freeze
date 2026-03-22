# 架构说明（临床端 + 服务端解耦版）

## 1. 目标

当前架构以“医生端应用独立、服务端独立部署、运维入口独立”作为目标：

- 医生端仅承载临床操作，不承载启停模型。
- 服务端仅承载数据、推理、鉴权、审计。
- 运维入口与医生入口彻底分离。

## 2. 启动入口分工

- `run_doctor.py`：医生端 UI（`doctor_app/`）
- `run_ops.py`：运维控制台 UI（`ops_console/`，默认不管理后端进程）
- `run_server.py`：后端 API（`backend/`）
- `run.py`：过渡入口（已下线）

脚本总览见：[docs/RUNTIME_SCRIPT_MAP.md](/Users/liuruixi/Documents/Code/myopia_app/docs/RUNTIME_SCRIPT_MAP.md)。

## 3. 模块分层

```text
doctor_app (医生端 SPA)
   |
   | HTTP JSON (/api 代理到后端)
   v
api.py (FastAPI 应用组装层)
   |
   +--> routers/auth.py     (/v1/auth/*)
   +--> routers/clinical.py (/v1/clinical/*)
   +--> routers/ops.py      (/v1/ops/*)
   +--> routers/assets.py   (资产相关)
   |
   +--> dependencies/rbac.py + security/auth.py
           |
           v
db/models/domain.py + PostgreSQL + 对象存储 + 模型目录

ops_console (运维端 UI)
   |
   | HTTP JSON (/api 代理到后端)
   v
同一后端服务（受 RBAC 约束）
```

## 4. 路由域与权限边界

- 认证域：`/api/v1/auth/*`
- 临床域：`/api/v1/clinical/*`
- 运维域：`/api/v1/ops/*`

权限基线：

- `doctor` / `operator`：仅临床域
- `ops`：运维域（可含必要只读临床态）
- `admin`：全域

## 5. 推理链路（保持不变）

推理核心仍由 `inference_service.py` 负责：

- 路由规则：`routing_rules()`
- 预处理：`preprocessing.py`
- 模型发现/加载：`model_store.py` + `model_defs.py`

这部分与 UI 拆分解耦，便于单元测试与独立发布。

## 6. 为什么这样拆分

- 医生端去运维能力，降低误操作风险。
- 运维动作独立并可审计，满足可追溯要求。
- 后端独立部署，支持标准化运维（systemd/docker/k8s）。
- UI 变更与推理服务变更可独立发布，降低联动成本。
