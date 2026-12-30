---
name: li-profile
description: "LinkedIn 个人主页打分与改写：按 12 项评分表给 100 分制打分，逐项改写失分处——标题、关于、经历、精选、横幅。用户说「帮我看看领英主页」时用。"
metadata:
  version: "today.1"
  today:
    category: career
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# li-profile（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：「我的 LinkedIn 主页还行吗」「帮我改 headline/about」
- **用**：求职前的门面检查
- **不用**：简历（用 résumé 类技能）
- **不用**：编造经历

## 怎么做

1. 照参考文献的 12 项评分表逐项打分（给分理由）。
2. 只改低分项：给出改写后的原文（英文/中文按你主页语言）。
3. 给 3 个可选 headline 与 2 个 banner 建议。

## 规则

- 改写只能基于你给的事实，缺就标「待补」。
- 分数按表计算，不拍脑袋。
