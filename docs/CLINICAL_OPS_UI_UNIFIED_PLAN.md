# 临床端独立软件 + 服务端独立部署实施方案（终态版）

## 1. 终态定义

你的最终要求定义为以下架构：

- 医生端应用：独立客户端软件，仅用于医生操作（登录、录入、预测、回看）。
- 服务端：独立后端服务，仅用于数据存储、模型推理、权限与审计。
- 运维能力：独立于医生端，不进入医生软件主流程。

结论：`app` 与 `boot` 在终态不应共享同一启动脚本。

## 2. 当前态与目标态

当前态（仓库现状）：

- 历史上曾由 `run.py` + `launcher_server.py` 同时承载医生入口与运维入口（`run.py` 已下线）。
- 医生端和运维端仍在同一进程入口下分路径访问。

目标态（交付后）：

- 医生客户端独立发布（建议桌面化打包）。
- 服务端独立部署与启动（systemd/docker/k8s）。
- 运维控制台独立入口与部署，不由医生客户端携带。

## 3. 系统边界与通信

医生客户端仅访问：

- `POST /api/v1/auth/login`
- `GET /api/v1/auth/me`
- `POST /api/v1/auth/logout`
- `/api/v1/clinical/*`

运维控制台仅访问：

- `/api/v1/ops/*`
- 运维专属服务管理接口（非临床端）

服务端职责：

- PostgreSQL 数据存储
- 对象存储（图像资产）
- 模型加载与推理
- RBAC 鉴权与审计日志

## 4. 信息架构（按产品拆分）

医生端 IA：

- 登录
- 工作台
- 患者中心
- 随访中心
- 预测中心
- 资产中心
- 个人设置（非运维设置）

运维端 IA：

- 服务健康
- 模型管理
- 数据库维护
- 审计追踪
- 运维动作历史

## 5. 接口域划分（必须）

- 临床域：`/api/v1/clinical/*`
- 运维域：`/api/v1/ops/*`
- 认证域：`/api/v1/auth/*`

禁止项：

- 医生端调用任何 `/api/v1/ops/*`
- 运维接口复用临床 token 权限
- 仅靠前端隐藏按钮实现隔离

## 6. 权限与审计（强约束）

角色：

- `doctor`
- `operator`
- `ops`
- `admin`

权限基线：

- `doctor/operator`：仅临床域
- `ops`：运维域 + 必要只读临床态
- `admin`：全域

审计要求：

- 运维关键动作必须写入 `audit_logs`
- 字段至少包括：`action`、`actor`、`target_type`、`target_id`、`detail_json`、`created_at`

## 7. 代码级改造清单（按仓库）

后端新增：

- `backend/myopia_backend/routers/auth.py`
- `backend/myopia_backend/routers/ops.py`
- `backend/myopia_backend/security/auth.py`
- `backend/myopia_backend/dependencies/rbac.py`

后端修改：

- `backend/myopia_backend/api.py`
  - 注册 `auth`、`clinical`、`ops` 路由
  - 对各域挂载角色依赖
- `backend/myopia_backend/routers/clinical.py`
  - 统一前缀到 `/v1/clinical`
  - 增加角色限制
- `backend/myopia_backend/db/models/domain.py`
  - 若启用账号登录，补充用户认证字段（如 `password_hash`、`last_login_at`）
- `backend/alembic/versions/*`
  - 增加认证/权限相关迁移

医生端前端：

- 新建目录建议：`doctor_app/`（独立于现有 `frontend/`）
- 页面与脚本：
  - `doctor_app/index.html`
  - `doctor_app/app.js`
  - `doctor_app/styles.css`
- 只保留临床功能，不包含服务启停逻辑

运维端前端：

- 新建目录建议：`ops_console/`
- 页面与脚本：
  - `ops_console/dashboard.html`（主入口）
  - `ops_console/dashboard.js`（主逻辑）
  - `ops_console/styles.css`
- 现有 `frontend/boot.html`、`frontend/boot.js` 迁移后可下线或仅保留过渡期
- `ops_console/boot.html`、`ops_console/boot.js` 已下线，`/ops/launcher` 自动跳转到 `/ops/dashboard`

启动与部署脚本：

- 新增 `run_doctor.py`：仅服务医生端 UI（不含运维入口）
- 新增 `run_server.py`：仅启动后端 API
- 新增 `run_ops.py`：仅服务运维控制台（如仍保留 web 运维）
- `run.py` 已下线

当前命令约定（已可执行）：

- 医生端 UI：`python run_doctor.py --host 0.0.0.0 --port 8787 --backend-host 127.0.0.1 --backend-port 8000`
- 后端服务：`python run_server.py --host 0.0.0.0 --port 8000`
- 运维控制台：`python run_ops.py --host 0.0.0.0 --port 8788 --backend-host 127.0.0.1 --backend-port 8000`
  - 默认仅做状态探测和 API 代理，不管理后端进程
  - 仅开发联调可显式开启：`--allow-process-control`

## 8. 迁移路线（分三阶段）

### 阶段 A：边界先行（1 周）

- 后端完成 `/auth`、`/clinical`、`/ops` 三域拆分
- 落地 RBAC 与审计
- 保留现有前端不动，先验证后端边界正确

验收：

- `doctor` 访问 `/ops` 返回 403
- 运维动作可在 `audit_logs` 查询

### 阶段 B：客户端拆分（1~2 周）

- 从 `frontend` 抽离医生端到 `doctor_app/`
- 从 `frontend/boot` 抽离运维端到 `ops_console/`
- 医生端入口改为独立客户端部署地址
- 医生端与运维端分别通过 `run_doctor.py`、`run_ops.py` 启动，互不暴露页面入口

验收：

- 医生端不再含运维 UI 与启停逻辑
- 运维端不再暴露临床操作入口

### 阶段 C：部署解耦（1 周）

- 服务端独立部署（含 DB/对象存储/模型目录）
- 医生客户端独立发布（建议 Tauri/Electron 打包）
- 运维端限制在内网或 VPN
- 运维端默认不管理后端进程，后端生命周期由 `run_server.py`/systemd/docker 统一管理
- 提供部署模板：`deploy/systemd/*`、`deploy/docker/docker-compose.phase_c.yml`、`deploy/env/*`
- 提供执行清单：`docs/PHASE_C_DEPLOYMENT_CHECKLIST.md`

验收：

- 医生端与服务端启动生命周期相互独立
- 任一端升级不强依赖另一端重启
- 重启运维端不影响后端 API 进程

### 阶段 D：Ops 后台能力建设（测试窗口，1~2 周）

- 在 `ops_console` 提供测试窗口：`/ops/dashboard`
- 增加用户管理接口：`/v1/ops/users*`
- 增加受控数据库可视化接口：`/v1/ops/db/tables*`（白名单只读）
- 审计中心联动：用户管理动作写入 `audit_logs`
- 增加管理员初始化脚本：`backend/scripts/bootstrap_admin.py`
- 兼容的 `/v1/users*` 收口为仅 `ops/admin` token 可访问（建议逐步下线）

验收：

- `ops/admin` 可在测试窗口完成用户创建/改角色/启停用/重置密码
- `ops/admin` 可查看审计日志与白名单表结构/分页数据
- 非 `ops/admin` 账号访问 `/v1/ops/*` 返回 403

## 9. 验收标准（最终）

功能：

- 医生端可完成：建档 -> 随访 -> 预测 -> 回看
- 服务端可稳定提供：存储 + 推理 + 查询
- 运维端可完成：健康检查、模型管理、DB 维护、审计查看

安全：

- 临床/运维接口跨域访问受 RBAC 严格限制
- 所有高风险运维动作可追溯

运维：

- 服务端可以无医生客户端参与独立维护
- 医生客户端不可执行任何服务启停动作

## 10. 过渡期说明

在迁移完成前，可以临时保留当前单脚本模式用于开发联调；  
但该模式仅作为过渡，不作为最终交付形态。

---

本文件是当前唯一执行基线。  
原有两份文档保留用于背景参考，不再作为实施主文档。
