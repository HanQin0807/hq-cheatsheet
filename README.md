# hq-cheatsheet

一个 Codex skill，把课件、讲义、作业和样题整理成两份可搜索、可打印的复习 PDF。Skill 名称为 `make-cheatsheets`。

## 生成什么

| 文件 | 内容 | 默认版式 |
|---|---|---|
| `<Course>_Full_Review.pdf` | 按讲次整理概念、公式和方法对照，逐题讲解原例题。每组公式下方说明用途、适用条件及符号。 | A4 竖版三列，黑白，正文 6.5 pt |
| `<Course>_Core_Formula_Quickref.pdf` | 提取常用公式和关键术语，保留符号释义、适用条件和回查位置。 | A4 横版三列，黑白 |

## FITE7410 模板预览

这两份 PDF 展示默认排版。页面保留原来的方向、三栏结构和少量首页文字，其余课程内容已用灰条遮挡。PDF 为图像版。

| 完整复习版 · A4 竖版 | 核心公式速查版 · A4 横版 |
|---|---|
| [![完整复习版首页](examples/full-review.png)](examples/full-review.pdf) | [![核心公式速查版首页](examples/core-formulas.png)](examples/core-formulas.pdf) |
| [查看 PDF（8 页）](examples/full-review.pdf) | [查看 PDF（2 页）](examples/core-formulas.pdf) |

## 在 Codex 中使用

1. 将本仓库克隆到你的课程工作区下的 `.agents/skills/make-cheatsheets`。如果已经安装此 skill，可以跳过这一步。

   ```bash
   git clone https://github.com/HanQin0807/hq-cheatsheet.git .agents/skills/make-cheatsheets
   ```

2. 在该工作区打开 Codex，上传课件、例题和样题。若有考纲，或老师指定的页数和语言，也一并提供。
3. 发送下面的提示词。

   > 用 `$make-cheatsheets` 根据我上传的课件和例题，生成完整版和核心公式速查两份 PDF。

本地 skill 的目录规则见 [Codex skills 文档](https://developers.openai.com/codex/skills)。

## 仓库内容

- [SKILL.md](SKILL.md) — 资料核对、内容编写和 PDF 交付指令。
- [references/layout.md](references/layout.md) — 两份 PDF 的默认版式和条目示例。
- [agents/openai.yaml](agents/openai.yaml) — 显示名称和默认调用提示。

内容编写参考 [Jennifer-00/dense-cheatsheet-latex](https://github.com/Jennifer-00/dense-cheatsheet-latex) 的小节顺序、计算题步骤和学习目标检查方法。
