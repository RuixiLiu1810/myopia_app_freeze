# Doctor 端临床工作流重构执行单（文件/函数级）

## 1. 目标与边界

- 目标：将 Doctor 端从“演示式预测”改为“临床流程式预测”。
- 边界：仅调整 Doctor 端与 Clinical API 契约，不引入 Ops 能力到 Doctor。

## 1.1 执行进度（2026-03-20）

- 已完成：
  - Phase A A1/A2/A3：
    - 新增 `POST /v1/clinical/predictions/by-encounters`
    - 新增 `GET /v1/clinical/patients/{patient_id}/predictions`
    - 新增 `PredictionByEncountersRequest` 与 `PatientPredictionListItem`
  - Phase A A4：
    - 保留 `/v1/clinical/predict-assets`，并在代码中标注为兼容接口（Doctor UI 不再调用）
  - Phase B B1/B2/B3/B4：
    - 预测入口迁移到患者详情（就诊多选 + horizon 选择 + 提交）
    - 患者详情新增预测历史列表与详情弹窗
    - `renderQuickPredict()` 改为流程导航页，不再作为直接预测入口
  - Phase C C1/C2：
    - 删除跳过登录入口与对应事件
    - 预测主链路不再依赖 `sessionAssets`（资产仅用于 encounter 录入辅助）
  - Phase D（部分）：
    - `smoke_test_clinical_api.py` 已覆盖新接口回归
- 待完成：
  - Phase D D1/D2：
    - 补齐认证/权限异常路径（401/403）验收脚本
    - 增加 doctor 端流程级手动验收清单执行记录

## 2. 终态流程（必须达成）

1. 登录
2. 患者列表
3. 患者详情（时间线）
4. 选择已有 encounter 记录发起预测
5. 预测结果自动写入 prediction_run
6. 在患者时间线回看历史预测

## 3. Phase A：后端契约收口（2~3 天）

### A1. 新增“按 encounter 预测”接口

- 文件：`backend/myopia_backend/routers/clinical.py`
- 任务：
  - 新增 `POST /v1/clinical/predictions/by-encounters`
  - 入参：
    - `patient_id: int`
    - `encounter_ids: list[int]`（1~5）
    - `horizons: list[int]`
    - `device: str | null`
  - 校验：
    - encounter 必须都属于同一 patient
    - encounter 需包含 `se` 和可解析图像资产
  - 出参至少包含：
    - `prediction_run_id`
    - `used_seq_len`
    - `used_horizons`
    - `predictions`
    - `models`
    - `latency_ms`

### A2. 预测历史查询接口（患者维度）

- 文件：`backend/myopia_backend/routers/clinical.py`
- 任务：
  - 新增 `GET /v1/clinical/patients/{patient_id}/predictions`
  - 支持 `limit/offset`
  - 返回按 `created_at desc` 排序

### A3. Schema 与契约

- 文件：`backend/myopia_backend/schemas.py`
- 任务：
  - 新增 `PredictionByEncountersRequest`
  - 新增 `PatientPredictionListItem`
  - 为以上接口补 response model

### A4. 兼容策略

- 文件：`backend/myopia_backend/routers/assets.py`
- 任务：
  - 保留 `/v1/clinical/predict-assets`（兼容）
  - 在注释和文档中标记“Doctor UI 不再调用”

## 4. Phase B：Doctor 信息架构重构（3~4 天）

### B1. 移除技术参数出现在预测主流程

- 文件：`doctor_app/app.js`
- 任务：
  - 在 `renderQuickPredict()` 中删除 API Base / Model Dir / Device 编辑区
  - 保留系统诊断仅在 `/system` 页面

### B2. 预测入口迁移到患者详情

- 文件：`doctor_app/app.js`
- 任务：
  - 在 `renderPatientDetail()` 中新增“发起预测”按钮与预测抽屉/弹窗
  - 在弹窗中展示该患者 encounters 列表（日期、SE、是否有图像）
  - 支持多选 encounter 作为预测输入
  - 根据选中数动态计算 horizon 可选范围

### B3. 提交流程改造

- 文件：`doctor_app/app.js`
- 任务：
  - 新增 `submitPredictionByEncounters(patientId, encounterIds, horizons)`
  - 调用新接口 `/v1/clinical/predictions/by-encounters`
  - 成功后刷新当前患者“预测历史”区块
  - 失败时给出字段级错误提示

### B4. 预测历史与结果回看

- 文件：`doctor_app/app.js`
- 任务：
  - 在 `renderPatientDetail()` 增加“预测历史卡片”
  - 调用 `/v1/clinical/patients/{id}/predictions`
  - 点击单条可展开查看：
    - horizons
    - predictions
    - 模型版本
    - 执行时间

## 5. Phase C：权限与一致性修复（1~2 天）

### C1. 取消跳过登录

- 文件：`doctor_app/index.html`, `doctor_app/app.js`
- 任务：
  - 删除 `#login-skip` 按钮
  - 删除对应事件处理分支

### C2. 去除 sessionAssets 主链路依赖

- 文件：`doctor_app/app.js`
- 任务：
  - 预测流程不再依赖 `sessionAssets`
  - 资产页保留上传能力，但只用于 encounter 录入辅助，不直连预测主流程

## 6. Phase D：验收与回归（2 天）

### D1. 临床流程验收

- 用例：
  - 新建患者 -> 新建 3 条 encounter -> 发起预测 -> 查看历史预测
  - 退出重登后仍可回看同一 prediction_run

### D2. 接口验收

- 必测：
  - 未登录访问预测接口返回 401
  - 非 doctor/operator/admin 访问临床预测返回 403
  - encounter 与 patient 不匹配返回 400

### D3. 回归清单

- `patients` 列表/详情功能无回归
- `encounters` 新增功能无回归
- `assets` 上传与在 encounter 选择功能可用

## 7. 代码变更清单（预期）

- `backend/myopia_backend/schemas.py`
- `backend/myopia_backend/routers/clinical.py`
- `backend/myopia_backend/routers/assets.py`（仅标注兼容）
- `doctor_app/index.html`
- `doctor_app/app.js`
- `docs/ARCHITECTURE.md`（流程更新）

## 8. 上线门槛（必须全部满足）

1. 预测必须绑定 patient + encounter
2. Doctor 端不再通过 base64 上传驱动预测
3. 删除跳过登录入口
4. 患者详情可回看预测历史
5. 任意刷新后不丢失预测历史上下文
