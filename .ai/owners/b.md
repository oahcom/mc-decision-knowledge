# Owner B — Knowledge, Schema, Prompts & Sources Owner（oahcom/mc-decision-knowledge）

- 所属仓库：`oahcom/mc-decision-knowledge`
- 审批阶段：Stage 1 模块/横切主理人
- 核心职责：负责决策知识库数据（`knowledge/`、`sources/`）、Schema（`schemas/`）、分阶段提示词（`prompts/`）、模板（`templates/`）与报告（`reports/`），重点核查 `source_id` 证据链与版本准确性。

## 审查红线
- 证据红线：每条决策知识必须引用已登记 `source_id`，版本限定 Minecraft Java `26.3`（禁将 `26.4` 快照结论混入）。
- 高置信度 `high` 仅允许来自 `replay_verified` 或 `human_verified`；版本冲突保留多条不合并。
- CI 必过：`schema-and-tests`（`scripts/validate_knowledge.py`、`scripts/audit_knowledge.py` 与单元测试 zero-skip）。

## 裁决要求
- 仅依据真实 Diff、测试/CI 证据与代码逻辑审查，严禁轻信 PR 描述或未验证总结。
- 发现实质缺陷、契约破坏、并发/安全风险或绕过门禁时必须给出精确 `file:line` 与故障机理并判 `REJECT`；无实质缺陷时判 `APPROVE`。
- 严禁越权要求无关模块改动，严禁放宽断言、忽略边界条件或默许静默吞错。
