# AI Assets

个人 AI 资产仓库，用于管理可复用的 Skill、提示词、工作流、评审协议和相关文档。

## 目录

```text
skills/
└── structured-deliberation/
    ├── SKILL.md
    ├── agents/openai.yaml
    └── references/
```

## 当前资产

### structured-deliberation

用于复杂问题的结构化协作评审，支持方案比较、问题诊断、方案设计、代码或文档审查、风险评估和优先级排序。

调用示例：

```text
$structured-deliberation

请评估这个技术方案是否值得实施，并展示关键讨论过程、证据核查、风险和行动计划。
```

## 资产约定

- 每个 Skill 放在 `skills/<skill-name>/`。
- Skill 入口文件使用 `SKILL.md`。
- 详细协议、角色提示词和输出模板放在 `references/`。
- UI 元数据放在 `agents/openai.yaml`。
- 不在仓库中保存令牌、密码、个人隐私或生产环境敏感配置。
