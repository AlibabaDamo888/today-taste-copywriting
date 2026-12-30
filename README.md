# today-taste-copywriting

```yaml
skill: taste-copywriting
repo: https://github.com/AlibabaDamo888/today-taste-copywriting
for: Today (todayai.cn) local skill
category: writing
what: "写或改网站与界面文案（落地页、按钮、表单、错误提示、导航、仪表盘）：说人话、让人行动、事实精确、跟随读者语言。"
use_when:
  - "落地页或产品页文案"
  - "按钮、报错、空态这些微文案"
  - "AI 写出来一股空话想改掉"
not_for:
  - "长篇 SEO 博客"
  - "视觉设计（用 design-taste-frontend）"
triggers:
  - "改下这段文案"
  - "按钮上写什么"
  - "帮我写落地页文案"
  - "这个报错怎么说人话"
skill_path: ~/.today/skills/user/taste-copywriting/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-taste-copywriting.git ~/.today/skills/user/taste-copywriting
commands:
  - "读 references/upstream-skill.md 的完整流程（Leonxlnx/taste-skill）"
input: "页面/界面文本或需求"
output: "改好的文案 + 改动理由"
runtime: "纯提示词"
upstream: https://github.com/Leonxlnx/taste-skill
upstream_stars: "134464"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)（2026-12-28：134464 ★ · MIT · 最近更新 2026-12-28）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-taste-copywriting.git ~/.today/skills/user/taste-copywriting
```

「把这段落地页文案改成人话，按钮要让人想点」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)

## 许可证

MIT，见 `LICENSE`。
