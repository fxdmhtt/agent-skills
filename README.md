# Agent Skills

按 [Agent Skills 规范](https://agentskills.io/specification) 组织的可复用技能集合。每个技能可以单独取用。

## 技能目录

| 技能 | 用途 |
| --- | --- |
| [wander](skills/wander/SKILL.md) | 从用户的关注点出发，跨领域寻找新问题，查证线索并保存进度。用户叫停时汇总已有发现。 |

## 使用

将所需技能的完整目录放入客户端支持的技能目录。以 Codex 项目级使用为例，将 `skills/wander/` 放在目标项目的 `.agents/skills/wander/`，确保入口为 `.agents/skills/wander/SKILL.md`。

在 Codex 识别技能后，可以这样调用。

> $wander 围绕我最近做技术选型时反复权衡的问题，试跑一轮，收网时附上关键证据。

如果希望持续探索，省略轮数限制，结束时发送「收网」。若客户端直接中断，回到同一项目后可以发送「$wander 只汇总上次成果」。恢复范围取决于已保存的记录。

## 新增技能

1. 在 `skills/` 下创建与技能同名的目录，例如 `skills/example-skill/`。
2. 在目录内创建 `SKILL.md`，用 YAML 前置元数据声明 `name` 和 `description`。`name` 与目录名一致，`description` 说明功能和适用场景。
3. 按需添加 `scripts/`、`references/` 或 `assets/`，并在上方目录表中登记该技能。
