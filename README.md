# AI Assets

用于管理可复用的 AI Skill、提示词、工作流、评审协议和相关文档。

## 快速开始

### 安装 Skill

将目标 Skill 复制到 Codex 的 Skill 目录。Windows PowerShell 示例：

```powershell
$target = Join-Path $HOME '.codex\skills\structured-deliberation'
New-Item -ItemType Directory -Path (Split-Path $target) -Force | Out-Null
Copy-Item -Recurse -Force '.\skills\structured-deliberation' $target
```

macOS 或 Linux 示例：

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R skills/structured-deliberation "${CODEX_HOME:-$HOME/.codex}/skills/"
```

### 调用 Skill

```text
$structured-deliberation

请评估这个技术方案是否值得实施，并展示关键讨论过程、证据核查、风险和行动计划。
```

完整使用说明见 [docs/structured-deliberation-usage.md](docs/structured-deliberation-usage.md)。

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

## 资产约定

- 每个 Skill 放在 `skills/<skill-name>/`。
- Skill 入口文件使用 `SKILL.md`。
- 详细协议、角色提示词和输出模板放在 `references/`。
- UI 元数据放在 `agents/openai.yaml`。
- 不在仓库中保存令牌、密码、个人隐私或生产环境敏感配置。

## 版本与贡献

- 每个 Skill 使用独立目录和自己的 `SKILL.md`。
- 影响使用方式的修改应同步更新使用说明和示例。
- 提交前检查 frontmatter、相对引用和敏感信息。
- 复杂 Skill 可以在 `references/` 中拆分协议、角色和输出模板，入口文件保持简洁。
