# structured-deliberation 使用说明

`structured-deliberation` 是一个通用的结构化协作评审 Skill。它适合需要比较方案、分析根因、设计流程、审查代码或文档、评估风险和排序任务的复杂问题。

## 一、它解决什么问题

复杂问题通常同时包含事实、假设、判断和取舍。直接让一个代理给出答案，容易遗漏反例，也难以追溯结论依据。

这个 Skill 会把任务拆成几个阶段：

1. 明确问题、目标、约束和评价标准。
2. 选择合适的评审模式和角色。
3. 让不同视角独立分析。
4. 对关键观点进行交叉质询。
5. 核查事实、推论和假设。
6. 综合结果，保留重要分歧和少数意见。
7. 输出结论、风险、验证条件和行动计划。

正方、反方和评估代理是 `compare` 模式的一种组合。Skill 的通用能力是多视角评审，而不是固定的二元辩论。

## 二、安装

### 2.1 从仓库安装到 Codex

Skill 目录应位于 `$CODEX_HOME/skills`。没有设置 `CODEX_HOME` 时，通常使用 `$HOME/.codex/skills`。

Windows PowerShell：

```powershell
$root = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
$target = Join-Path $root 'skills\structured-deliberation'
New-Item -ItemType Directory -Path (Split-Path $target) -Force | Out-Null
Copy-Item -Recurse -Force '.\skills\structured-deliberation' $target
```

macOS 或 Linux：

```bash
SKILL_ROOT="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$SKILL_ROOT"
rm -rf "$SKILL_ROOT/structured-deliberation"
cp -R skills/structured-deliberation "$SKILL_ROOT/"
```

如果目标目录已经存在，复制操作会以仓库版本覆盖本地版本。保留本地修改前，请先备份或提交它们。

### 2.2 验证安装

检查目录中至少包含以下文件：

```text
structured-deliberation/
├── SKILL.md
├── agents/openai.yaml
└── references/
    ├── modes.md
    ├── output-template.md
    ├── prompts.md
    ├── protocol.md
    └── roles.md
```

在支持 Skill 列表的 Codex 环境中，应该可以看到 `structured-deliberation`。如果没有出现，重新打开当前会话或检查 Skill 根目录是否与当前环境一致。

## 三、调用方式

### 3.1 显式调用

```text
$structured-deliberation

请评估是否将现有多仓后端合并为模块化单体。
重点分析研发效率、运行稳定性、运维成本和未来拆分成本。
需要展示关键讨论过程、证据核查、风险和行动计划。
```

### 3.2 自然语言调用

在支持自动发现的环境中，也可以直接描述需求：

```text
请用结构化协作评审的方式，分析这个方案是否值得实施。
```

对于普通问答、简单改写和一步操作，不建议强制启用完整评审流程。

## 四、评审模式

| 模式 | 适用场景 | 主要产出 |
| --- | --- | --- |
| `compare` | 技术方案、供应商、架构或工具比较 | 比较矩阵、推荐结果、采用条件 |
| `diagnose` | 故障、缺陷、性能问题或流程异常 | 根因假设、验证路径、修复建议 |
| `design` | 系统、流程、功能或治理方案设计 | 角色、边界、输入、分支、结果和验收条件 |
| `review` | 代码、文档、架构、发布或测试计划审查 | 问题清单、严重度、修改建议 |
| `risk-assess` | 发布、迁移、集成、安全或高影响变更 | 风险、控制措施、残余风险和触发条件 |
| `prioritize` | 需求、缺陷、项目或治理事项排序 | 排序结果、评价依据、取舍说明 |

可以在请求中直接指定模式：

```text
评审模式使用 risk-assess，重点检查数据迁移、回滚和权限风险。
```

没有指定模式时，编排器会根据问题自动判断。一个任务可以有一个主模式和一个辅助模式，例如使用 `review` 检查方案，再用 `risk-assess` 评估发布风险。

## 五、输入模板

自然语言输入已经足够。对于高风险任务，建议提供以下结构化信息：

```yaml
task:
  mode: compare
  question: 是否采用方案 A
  objective: 选择适合当前团队和交付周期的方案
  context:
    - 当前系统状态
    - 团队规模
    - 已有迁移或实施进度
  options:
    - 方案 A
    - 方案 B
    - 暂不变更
  constraints:
    - 不能影响生产系统
    - 需要支持渐进式迁移
  criteria:
    - 研发效率
    - 稳定性
    - 成本
    - 可逆性
  evidence_sources:
    - 源码路径
    - 设计文档
    - 测试结果
  risk_level: high
  output_detail: full
```

### 字段说明

| 字段 | 说明 |
| --- | --- |
| `mode` | `compare`、`diagnose`、`design`、`review`、`risk-assess` 或 `prioritize` |
| `question` | 需要回答的核心问题 |
| `objective` | 希望得到的结果 |
| `context` | 背景、当前状态和已知事实 |
| `options` | 候选方案，诊断任务可以省略 |
| `constraints` | 时间、成本、技术、权限和业务限制 |
| `criteria` | 用于比较或判断的评价标准 |
| `evidence_sources` | 源码、文档、数据、测试或外部资料 |
| `risk_level` | `low`、`medium` 或 `high` |
| `output_detail` | `brief`、`standard` 或 `full` |

## 六、角色和执行方式

### 6.1 默认角色

| 角色 | 作用 |
| --- | --- |
| 独立分析者 | 从主要目标出发分析方案或问题 |
| 挑战者 | 查找隐藏假设、反例和失败模式 |
| 领域评审者 | 检查业务、技术、安全、数据、测试或运维约束 |
| 证据核查者 | 检查重要主张的证据强度 |
| 综合评审者 | 形成结论、风险和行动计划 |

### 6.2 风险路由

| 风险等级 | 默认方式 |
| --- | --- |
| `low` | 单代理按多个视角依次分析 |
| `medium` | 独立分析者、挑战者和综合评审者 |
| `high` | 增加领域评审者和证据核查者，并强制验证计划 |

当环境支持独立代理时，首轮角色应相互隔离。环境不支持代理时，Skill 会在同一代理中分段模拟角色，并在结果中披露这一点。

## 七、评审过程

### 7.1 问题建模

先明确问题、目标、候选方案、约束、评价标准和风险等级。如果缺失信息会改变结论，应先请求补充，或者把结论降级为证据不足。

### 7.2 独立分析

首轮分析不看其他角色的结论。每个角色都应说明事实、判断、证据、反例、风险和信心等级。

### 7.3 交叉质询

挑战者先承认方案最强的价值，再检验隐藏假设和失败模式。领域评审者检查领域约束。证据核查者只处理会影响结论的关键主张。

### 7.4 证据分类

| 标记 | 含义 |
| --- | --- |
| `confirmed` | 可以由源材料、数据、代码或测试直接确认 |
| `supported_inference` | 基于确认事实得到的合理推论 |
| `assumption` | 尚未被充分证明的前提 |
| `contradicted` | 与现有证据冲突 |
| `insufficient_evidence` | 当前资料无法判断 |

### 7.5 结论状态

| 状态 | 含义 |
| --- | --- |
| `supported` | 证据充分且没有未处理的阻塞风险 |
| `conditionally_supported` | 方向合理，但必须满足门禁或验证条件 |
| `not_supported` | 现有证据不支持继续采用 |
| `insufficient_evidence` | 关键事实未确认，暂时不能可靠判断 |

代理投票只能用于展示意见分布，不能替代证据核查。

## 八、输出内容

默认输出以下内容：

1. 结论和结论状态。
2. 问题、目标、约束和评价标准。
3. 各视角的核心判断和证据。
4. 关键讨论过程。
5. 证据分类和未验证项。
6. 风险、门禁和触发条件。
7. 行动计划和复审时间。
8. 少数意见和未解决分歧。

高风险任务应保留完整报告结构。简短任务可以只保留结论、关键证据、风险和行动计划。

## 九、示例

### 9.1 技术方案比较

```text
$structured-deliberation

mode: compare
question: 是否将 12 个后端仓合并为模块化单体
options: 保持多仓、只合并代码仓、采用模块化单体
criteria: 研发效率、运行稳定性、运维成本、未来拆分能力
risk_level: high

请核查当前源码和构建配置，展示正方、反方、领域评审和证据核查过程。
```

### 9.2 故障诊断

```text
$structured-deliberation

mode: diagnose
question: 为什么订单列表在高峰期响应变慢
context:
  - 慢请求集中在 10:00 到 10:30
  - 数据库 CPU 同期升高
  - 最近发布了订单筛选改动

请区分已确认事实、根因假设和验证动作，不要直接把第一个猜测写成根因。
```

### 9.3 发布风险审查

```text
$structured-deliberation

mode: risk-assess
question: 这次数据库迁移是否可以进入生产
constraints:
  - 不能丢失订单和权限数据
  - 需要可执行回滚
  - 迁移窗口为 30 分钟

请给出发布门禁、回滚条件、监控指标和停止触发器。
```

## 十、常见问题

### Skill 没有被发现

检查 Skill 是否位于当前 Codex 使用的 `$CODEX_HOME/skills` 或 `$HOME/.codex/skills`。复制后重新打开会话，确认 Skill 列表已经刷新。

### 只想快速得到结论

将 `output_detail` 设置为 `brief`，或明确要求只输出结论、关键证据和行动计划。低风险任务不需要完整多代理流程。

### 代理无法并行运行

Skill 会模拟不同角色，但报告中会说明没有进行真正的独立代理运行。高风险任务应把结论降级到适合当前证据的状态，并给出后续验证计划。

### 代理意见相同

相同意见不等于证据充分。仍要检查证据来源、隐藏假设和反例。没有新的证据时应提前停止讨论。

### 结论有分歧

保留分歧，并判断它是事实争议、证据不足还是价值取舍。事实争议进入证据核查，价值取舍则由用户结合目标和约束做最终决定。

## 十一、安全和隐私

- 不要把令牌、密码、私钥、个人隐私或生产环境原始数据提交到仓库。
- 涉及生产发布、数据删除、权限变更、消息通知或外部系统写入时，Skill 只提供建议，不会自动执行。
- 外部资料必须标记来源和可信度。
- 高风险任务应尽量使用脱敏样本、临时环境和可回退操作。
- 将完整原始代理日志与最终整理报告分开保存，只保留完成审计所需的内容。

## 十二、扩展和维护

新增 Skill 时建议采用以下结构：

```text
skills/<skill-name>/
├── SKILL.md
├── agents/openai.yaml
└── references/
```

入口 `SKILL.md` 只放适用范围、核心流程和硬规则。较长的模式说明、提示词、协议和模板放入 `references/`，并从入口文件链接到它们。

影响调用方式的修改应同步更新 README 和本说明。修改后应检查 frontmatter、相对引用、示例命令和敏感信息，再提交到仓库。
