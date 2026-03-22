# Phase C 部署解耦清单（执行版）

## 1. 目标

- 后端生命周期由 `run_server.py`（或 systemd/docker）独立管理。
- 运维端 `run_ops.py` 默认不再启停后端进程。
- 医生端与运维端可独立升级，不互相绑定重启。

## 2. 本仓库已落地内容

- 独立入口：
  - `run_server.py`
  - `run_doctor.py`
  - `run_ops.py`
- 运维进程控制策略：
  - `run_ops.py` 默认关闭进程控制
  - 仅开发联调可启用：`--allow-process-control`
- 部署模板：
  - `deploy/systemd/myopia-server.service`
  - `deploy/systemd/myopia-ops.service`
  - `deploy/docker/docker-compose.phase_c.yml`
  - `deploy/env/server.env.example`
  - `deploy/env/ops.env.example`

## 3. 建议上线顺序

1. 部署并验证 `myopia-server`。
2. 执行数据库迁移（alembic 到 `head`）。
3. 部署 `myopia-ops` 到内网/VPN。
4. 发布医生端（Web 或桌面封装）并指向后端 API。

## 4. 验收脚本（手工命令）

```bash
# A. 后端健康
curl -sS http://127.0.0.1:8000/healthz

# B. 运维入口可访问
curl -i -sS http://127.0.0.1:8788/ops/dashboard | head

# C. 运维端不再直接管理后端进程（默认）
curl -i -sS -X POST http://127.0.0.1:8788/_launcher/start-backend | head

# D. 医生端入口独立
curl -i -sS http://127.0.0.1:8787/clinical | head
```

## 5. 验收标准

1. 重启 `myopia-ops` 不影响 `myopia-server`。
2. 关闭 `myopia-server` 后，`myopia-ops` 状态显示“后端不可达”。
3. 医生端无模型启停入口，仅进行临床业务操作。
4. 运维端仅在内网/VPN 可访问。
