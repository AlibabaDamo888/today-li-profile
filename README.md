# today-li-profile

```yaml
skill: li-profile
repo: https://github.com/AlibabaDamo888/today-li-profile
for: Today (todayai.cn) local skill
category: career
what: "LinkedIn 个人主页打分与改写：按 12 项评分表给 100 分制打分，逐项改写失分处——标题、关于、经历、精选、横幅。"
use_when:
  - "「我的 LinkedIn 主页还行吗」「帮我改 headline/about」"
  - "求职前的门面检查"
not_for:
  - "简历（用 résumé 类技能）"
  - "编造经历"
triggers:
  - "帮我看看领英主页"
  - "改一下我的 headline"
  - "主页怎么优化"
skill_path: ~/.today/skills/user/li-profile/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-li-profile.git ~/.today/skills/user/li-profile
commands:
  - "读 references/upstream-skill.md 的完整流程（Jakeschincariol/linkedin-agent-skill）"
input: "主页内容（文本或截图）+ 目标岗位"
output: "分数卡 + 改写稿"
runtime: "纯提示词"
upstream: https://github.com/Jakeschincariol/linkedin-agent-skill
upstream_stars: "5,000"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [Jakeschincariol/linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill)（2026-12-28：5,000 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-li-profile.git ~/.today/skills/user/li-profile
```

贴上你的主页文字，说「打分并帮我改写」。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词；上游评分表 rubric.json 已搬入 references/。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/rubric.json
references/upstream-skill.md
```

## 致谢

- 上游：[Jakeschincariol/linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill)

## 许可证

MIT，见 `LICENSE`。
