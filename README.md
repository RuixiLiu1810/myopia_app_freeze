# Myopia App（独立工程）

这是从实验仓库中拆分出来的独立工程目录，目标是保证：
- 前后端进程独立
- 核心函数模块化
- 部署路径清晰

## 工程结构

```text
myopia_app/
├── apps/                     # 运行时入口分层（server/doctor/ops/shared）
├── backend/                  # 后端 API 工程（独立）
├── doctor_app/               # 医生端 UI
├── ops_console/              # 运维端 UI
├── docs/                     # 架构与解释文档
├── models/                   # 推荐放置模型文件（可为空）
├── run_doctor.py             # 医生端入口
├── run_ops.py                # 运维端入口
├── run_server.py             # 后端入口
└── README.md
```

## 与旧目录关系

- 该工程不依赖 notebook 文件。
- 后端模型目录默认优先读取 `myopia_app/models`。
- 若该目录为空，会自动回退读取旧仓库的 `artifacts/models`（方便平滑迁移）。
- 拆分迁移说明见：[docs/REPO_SPLIT_MIGRATION.md](/Users/liuruixi/Documents/Code/myopia_app/docs/REPO_SPLIT_MIGRATION.md)

## 快速启动（开发）

推荐直接使用三端独立入口：

```bash
# 后端服务
python myopia_app/run_server.py --host 0.0.0.0 --port 8000

# 医生端 UI
python myopia_app/run_doctor.py --host 0.0.0.0 --port 8787 --backend-host 127.0.0.1 --backend-port 8000

# 运维端 Dashboard
python myopia_app/run_ops.py --host 0.0.0.0 --port 8788 --backend-host 127.0.0.1 --backend-port 8000
```

页面入口：

```text
医生端: http://127.0.0.1:8787/clinical
运维端: http://127.0.0.1:8788/ops/dashboard
```

## 过渡入口（已下线）

`run.py` 已删除，不再提供组合联调入口。  
如需联调，请分别启动：
- `run_server.py`
- `run_doctor.py`
- `run_ops.py`

## 独立入口（目标态）

```bash
# 与上方“推荐直接使用三端独立入口”一致
```

等价模块入口（便于后续打包）：

```bash
python -m apps.server.entry --host 0.0.0.0 --port 8000
python -m apps.doctor.entry --host 0.0.0.0 --port 8787 --backend-host 127.0.0.1 --backend-port 8000
python -m apps.ops.entry --host 0.0.0.0 --port 8788 --backend-host 127.0.0.1 --backend-port 8000
```

首次部署建议先初始化管理员账号：

```bash
cd myopia_app/backend
. .venv/bin/activate
python scripts/bootstrap_admin.py --username admin --password 'ChangeMe123!' --display-name 'System Admin'
```

运维测试窗口入口：

```text
http://127.0.0.1:8788/ops/dashboard
```

脚本分层总览：

- [docs/RUNTIME_SCRIPT_MAP.md](/Users/liuruixi/Documents/Code/myopia_app/docs/RUNTIME_SCRIPT_MAP.md)

### 1) 启动后端

```bash
cd myopia_app/backend
python3 -m venv .venv
. .venv/bin/activate
pip install -r ../requirements.txt
python scripts/run_backend.py --model-dir ../models --default-device cpu --host 0.0.0.0 --port 8000
```

### 2) 启动医生端（开发模式）

```bash
python myopia_app/run_doctor.py --host 0.0.0.0 --port 8787 --backend-host 127.0.0.1 --backend-port 8000
```

浏览器访问：

```text
http://127.0.0.1:8787/clinical
```

医生端页面默认通过同源 `/api` 代理访问后端。

## 阶段 C 部署模板

- 部署基线文档：[deploy/README.md](/Users/liuruixi/Documents/Code/myopia_app/deploy/README.md)
- 阶段 C 执行清单：[docs/PHASE_C_DEPLOYMENT_CHECKLIST.md](/Users/liuruixi/Documents/Code/myopia_app/docs/PHASE_C_DEPLOYMENT_CHECKLIST.md)
- 脚本解耦清单：[docs/PHASE_E_RUNTIME_DECOUPLE_PLAN.md](/Users/liuruixi/Documents/Code/myopia_app/docs/PHASE_E_RUNTIME_DECOUPLE_PLAN.md)
- Doctor 工作流重构执行单：[docs/DOCTOR_CLINICAL_REDESIGN_EXECUTION_PLAN.md](/Users/liuruixi/Documents/Code/myopia_app/docs/DOCTOR_CLINICAL_REDESIGN_EXECUTION_PLAN.md)
- systemd 模板：`deploy/systemd/`
- docker-compose 模板：`deploy/docker/docker-compose.phase_c.yml`
- 环境变量模板：`deploy/env/`

## 一轮验收

后端健康检查：

```bash
curl 'http://127.0.0.1:8000/healthz'
curl 'http://127.0.0.1:8000/model-info'
curl 'http://127.0.0.1:8000/limits'
```

后端冒烟：

```bash
cd myopia_app/backend
. .venv/bin/activate
python scripts/smoke_test_inference_api.py --model-dir ../models --data-dir ../../all --device cpu
```

核心单测：

```bash
cd myopia_app/backend
. .venv/bin/activate
python scripts/run_unit_tests.py
```

发布前一键检查：

```bash
cd myopia_app/backend
. .venv/bin/activate
python scripts/release_check_backend.py --model-dir ../models --data-dir ../../all --device cpu
```

契约回归：

```bash
cd myopia_app/backend
. .venv/bin/activate
python scripts/contract_check_backend.py --model-dir ../models --data-dir ../../all --device cpu
```

## 可解释性入口

- 架构文档：[docs/ARCHITECTURE.md](/Users/liuruixi/Documents/Code/myopia_app/docs/ARCHITECTURE.md)
- 自评文档：[docs/SELF_ASSESSMENT.md](/Users/liuruixi/Documents/Code/myopia_app/docs/SELF_ASSESSMENT.md)
- 路由解释脚本：`myopia_app/backend/scripts/explain_routing.py`
- 接口：`GET /routing-rules`、`GET /limits`
