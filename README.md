# Agent Skills

按 [Agent Skills 规范](https://agentskills.io/specification) 组织的可复用技能集合。每个技能可以单独取用。

## 技能目录

| 技能 | 用途 |
| --- | --- |
| [wander](skills/wander/SKILL.md) | 从当前项目的全部研究或指定主题出发，寻找新问题、新解释和意外联系。沿途查证并保存进度，收网时说明发现对研究的启发。 |

## 使用

将所需技能的完整目录放入客户端支持的技能目录。以 Codex 项目级使用为例，将 `skills/wander/` 放在目标项目的 `.agents/skills/wander/`，确保入口为 `.agents/skills/wander/SKILL.md`。

在 Codex 识别技能后，直接调用 `$wander` 就会从当前项目中获准了解的全部研究出发，持续探索。也可以先试跑一轮。

> $wander 试跑一轮，看看项目里哪些课题可能有我没注意到的联系。收网时附上关键证据。

也可以指定一个主题，沿着感兴趣的问题往外走。

> $wander 从我对城市夜间照明的研究出发，看看其他学科会怎样理解黑暗的价值。我说收网时再汇总。

持续探索时，发送「收网」即可停止并汇总。若客户端直接中断，回到同一项目后可以发送「$wander 只汇总上次成果」。恢复范围取决于已保存的记录。

## 新增技能

1. 在 `skills/` 下创建与技能同名的目录，例如 `skills/example-skill/`。
2. 在目录内创建 `SKILL.md`，用 YAML 前置元数据声明 `name` 和 `description`。`name` 与目录名一致，`description` 说明功能和适用场景。
3. 按需添加 `scripts/`、`references/` 或 `assets/`，并在上方目录表中登记该技能。
