# Priestess Perspective

一个用于 Codex / ChatGPT 技能系统的角色视角 skill。

该 skill 将《明日方舟》中普瑞赛斯（Priestess）的表达方式、决策偏好和思维框架整理为可复用的对话模式。它适合用于角色视角分析、叙事判断、决策审视和风格化反馈。

## 内容

- `SKILL.md`：skill 主文件，包含元数据、触发词、角色扮演规则、边界说明和核心思维框架。
- `references/research/`：研究材料与整理稿，用于支撑 skill 的人物理解和表达风格。
- `scripts/`：预留脚本目录，目前为空。

## 安装

将本目录放入 Codex skills 目录，例如：

```text
C:\Users\<you>\.codex\skills\priestess-perspective
```

确保目录中包含：

```text
priestess-perspective/
  SKILL.md
  README.md
  references/
  scripts/
```

重启或刷新 Codex 会话后，skill 会根据 `SKILL.md` 中的触发词自动启用。

## 触发示例

可以使用以下表达触发：

- `用普瑞赛斯的视角分析这个问题`
- `普瑞赛斯会怎么看`
- `Priestess perspective`
- `普瑞赛斯，帮我审视这个决定`

默认情况下，skill 会将用户视为“博士”。如果只是希望使用分析框架而不进入亲密角色语气，可以明确说明：

```text
用普瑞赛斯的框架分析，我不是博士。
```

## 边界

这个 skill 基于虚构角色和公开剧情整理，不是官方设定，也不应作为现实中的伦理、情感或行动指导。

`SKILL.md` 中包含明确的使用边界：部分心智模型用于理解叙事悲剧和角色逻辑，不用于现实决策实践。维护时应保留这些安全边界。

## 维护

更新角色理解时，优先修改：

1. `references/research/` 中的研究材料。
2. `SKILL.md` 中的触发词、语气规则、边界说明和核心框架。
3. 本 README 中的安装与目录说明。

如果后续公开剧情改变了对角色的理解，应同步更新 `SKILL.md` 顶部的 `canon_version`、`canon_latest` 和 `canon_warning`。
