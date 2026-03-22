# Phase E：运行时脚本解耦方案（Server / Doctor / Ops）

## 1. 背景与目标

当前痛点不是“功能缺失”，而是“运行时边界不清”：

- 三端入口脚本逻辑分散、重复。
- `launcher_server.py` 仍承载多角色路由与进程控制能力。
- 后续 Electron 打包时，Doctor/Ops 入口与依赖边界不够清晰。

本阶段目标：

- 保持现有命令可用（不破坏联调）。
- 明确三端运行时边界（server/doctor/ops）。
- 为后续 Electron 与部署拆分提供稳定入口。

## 2. 目标结构（建议）

```text
myopia_app/
├── apps/
│   ├── shared/               # 公共 CLI/配置助手
│   ├── server/               # server 入口
│   ├── doctor/               # doctor 入口
│   └── ops/                  # ops 入口
├── backend/                  # 唯一 DB 与模型访问方
├── doctor_app/               # 医生端静态资源
├── ops_console/              # 运维端静态资源
├── run_server.py             # 兼容包装器
├── run_doctor.py             # 兼容包装器
└── run_ops.py                # 兼容包装器
```

## 3. 当前已完成（本次落地）

- 新增 `apps/server/entry.py`、`apps/doctor/entry.py`、`apps/ops/entry.py`
- 新增 `apps/shared/cli.py`（统一 `env_int`）
- 根目录 `run_server.py` / `run_doctor.py` / `run_ops.py` 改为兼容包装器
- 历史过渡入口 `run.py` 已下线
- Ops 入口合并为单页 `dashboard`，`/ops/launcher` 仅保留重定向兼容
- 下线 `ops_console/boot.html` 与 `ops_console/boot.js`

说明：这一步为“结构解耦”，不改变运行行为。

## 4. 迁移流程（具体执行）

### 步骤 1：入口冻结（1 天）

- 新功能只加到 `apps/*`，不再向根目录 `run_*.py` 增加逻辑。
- 根目录脚本仅作为兼容入口保留。

验收：

- `python run_server.py` 与 `python -m apps.server.entry` 行为一致。
- `python run_doctor.py` 与 `python -m apps.doctor.entry` 行为一致。
- `python run_ops.py` 与 `python -m apps.ops.entry` 行为一致。

### 步骤 2：`launcher_server.py` 纵向拆分（2~3 天）

建议拆分文件：

- `apps/shared/backend_controller.py`：进程控制与状态探测
- `apps/shared/proxy.py`：`/api` 转发与 header 透传
- `apps/doctor/http_server.py`：Doctor-only HTTP handler
- `apps/ops/http_server.py`：Ops-only HTTP handler
- `apps/server/backend_runner.py`：纯后端启动器

验收：

- Doctor 进程不暴露 `/_launcher/*` 与 `/ops/*`
- Ops 进程不暴露 `/clinical` 与 `/doctor-static/*`
- 三端单测/冒烟脚本可独立运行

### 步骤 3：部署与打包对齐（2 天）

- systemd/docker 从根脚本切换到 `python -m apps.*.entry`
- Electron 主进程只拉起 Doctor/Ops 对应入口，不携带 Server 逻辑
- 文档统一：发布路径只保留三端独立命令

验收：

- 停止 Doctor/Ops 不影响 Server API
- Server 升级重启不依赖 Doctor/Ops 生命周期

## 5. 回滚策略

任一步骤失败时：

- 继续使用根目录兼容入口：`run_server.py` / `run_doctor.py` / `run_ops.py`
- 不需要回滚数据库迁移（本阶段不涉及 schema 变更）
- 仅回滚 `apps/*` 与导入改动即可

## 6. 风险与控制

- 风险：入口命令切换导致部署脚本失效  
  控制：过渡期保留双命令（根脚本 + 模块入口）并行。

- 风险：拆分 `launcher_server.py` 时路由回归  
  控制：先补 smoke 测试，再执行文件拆分。

## 7. 推荐下一步（紧接着做）

1. 新增三端 smoke 脚本（server/doctor/ops 各一条）
2. 把 systemd 模板改为模块入口（保留旧模板一版）
3. 再开始 Electron 外壳接入（Doctor 与 Ops 分别一个窗口/应用）
