# Runtime 脚本总览（已梳理）

## 1. 生产/发布建议入口（只用这 3 个）

1. `run_server.py`
   - 作用：启动后端 API（唯一 DB/模型访问方）
   - 等价：`python -m apps.server.entry`
2. `run_doctor.py`
   - 作用：启动医生端 UI（仅临床功能）
   - 等价：`python -m apps.doctor.entry`
3. `run_ops.py`
   - 作用：启动运维端 Dashboard（用户、审计、表查看、可选启停）
   - 等价：`python -m apps.ops.entry`

## 2. 过渡入口状态

- `run.py` 已下线（已删除）。
- 不再支持组合联调入口，统一改为三端独立启动。

## 3. 核心运行模块

- `apps/server/entry.py`
- `apps/doctor/entry.py`
- `apps/ops/entry.py`
- `apps/shared/cli.py`（公共 CLI 辅助）
- `launcher_server.py`（HTTP 路由 + /api 代理 + 可选进程控制）

## 4. Ops 入口现状

- 主入口：`/ops/dashboard`
- 兼容入口：`/ops/launcher`（302 跳转到 `/ops/dashboard`）
- 说明：`ops_console/boot.*` 已下线，不再维护双页面

## 5. 最小操作手册

```bash
# 1) backend
python run_server.py --host 127.0.0.1 --port 8000

# 2) doctor
python run_doctor.py --host 127.0.0.1 --port 8787 --backend-host 127.0.0.1 --backend-port 8000

# 3) ops
python run_ops.py --host 127.0.0.1 --port 8788 --backend-host 127.0.0.1 --backend-port 8000
```

## 6. backend/scripts 职责分组

- 启动与迁移
  - `backend/scripts/run_backend.py`
  - `backend/scripts/db_upgrade.py`
  - `backend/scripts/bootstrap_admin.py`
- 冒烟与回归
  - `backend/scripts/smoke_test_inference_api.py`
  - `backend/scripts/smoke_test_assets_api.py`
  - `backend/scripts/smoke_test_clinical_api.py`
  - `backend/scripts/contract_check_backend.py`
- 质量与发布
  - `backend/scripts/run_unit_tests.py`
  - `backend/scripts/release_check_backend.py`
  - `backend/scripts/explain_routing.py`
