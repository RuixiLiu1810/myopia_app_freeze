# Phase A DB/API Plan（稳定优先）

## 目标与原则

- 目标：在不影响现有预测能力的前提下，逐步补齐业务数据层（患者、随访、预测记录、文件元数据）。
- 原则：
  - 仅保留核心能力，避免过度设计。
  - 先可用、再扩展；每阶段都可独立验收。
  - 稳定性优先于功能数量。

---

## Phase 0：路由骨架与边界整理（当前阶段）

### 主要工作

- 将 `api.py` 从“大单文件”拆为“应用组装 + 路由模块”。
- 保持现有接口行为不变：
  - `GET /healthz`
  - `GET /model-info`
  - `GET /routing-rules`
  - `GET /limits`
  - `POST /predict`
  - `POST /predict-inline`
- 明确后续业务入口走 `/v1/*`（后续阶段实现）。

### 已交付文件

- `backend/myopia_backend/api.py`（应用组装层）
- `backend/myopia_backend/routers/system.py`
- `backend/myopia_backend/routers/inference.py`
- `backend/myopia_backend/routers/__init__.py`

### 验收标准

- 现有单元测试全部通过。
- 现有前端页面可继续调用预测接口。

---

## Phase A：数据库底座（PostgreSQL + ORM + Migration）

### 主要工作

- 引入 `SQLAlchemy 2.x`、`Alembic`、`psycopg`。
- 新建数据库基础模块：
  - `db/base.py`
  - `db/session.py`
  - `db/models/*`
- 首批核心表（最小集）：
  - `users`
  - `patients`
  - `encounters`
  - `prediction_runs`
  - `file_assets`
  - `audit_logs`
- 打通迁移链路：`alembic upgrade head`。

### 验收标准

- 本地可建库、可迁移、可回滚。
- 核心表结构可读写。

---

## Phase B：文件存储接入（对象与元数据解耦）

### 主要工作

- 接入 MinIO（或安全本地目录）存储图像。
- 数据库仅存文件元数据与关联关系。
- 预测请求支持 `file_asset_id`（兼容 `image_path` 过渡期）。
- 当前实现（2026-03-19）：已落地 `local` 存储后端与以下接口：
  - `POST /v1/files/upload-inline`
  - `GET /v1/files/{file_asset_id}`
  - `POST /v1/predict-assets`
  - `minio` 作为后续扩展项。

### 验收标准

- 上传后可查到 `file_assets` 记录。
- 预测流程可通过 `file_asset_id` 读取图像并成功推理。

---

## Phase C：业务 API 闭环（/v1）

### 主要工作

- 落地核心业务接口：
  - `/v1/patients`
  - `/v1/encounters`
  - `/v1/predictions`
- 复用现有 `predict_future()`，仅增加业务编排与落库。
- 增加最小审计记录（请求来源、关键动作、时间）。
- 当前实现（2026-03-19）：
  - `POST /v1/patients`
  - `GET /v1/patients`
  - `GET /v1/patients/{patient_id}`
  - `POST /v1/encounters`
  - `GET /v1/patients/{patient_id}/encounters`
  - `POST /v1/predictions`
  - `GET /v1/predictions/{prediction_run_id}`

### 验收标准

- 打通“患者建档 -> 随访录入 -> 发起预测 -> 结果留存”闭环。

---

## Phase D：联调与发布准备

### 主要工作

- 扩展测试矩阵：
  - 单测（核心逻辑）
  - 集成测试（API + DB）
  - 契约回归（前后端字段）
- 扩展发布检查脚本（数据库连通、迁移版本、关键接口探活）。
- 增加 `docker-compose` 本地一键依赖（backend + postgres + redis + minio）。

### 验收标准

- 发布前检查脚本可一键通过。
- 核心链路故障可快速定位。

---

## Phase E：运维与安全加固（后续并行）

### 主要工作

- 备份恢复流程（RPO/RTO）。
- 监控与告警（延迟、错误率、存储容量）。
- 审计报表与敏感字段最小化暴露。

### 验收标准

- 有可执行的恢复演练记录与监控指标基线。
