# 10 个开源教育 Skill · 核实清单

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#)
[![Skills](https://img.shields.io/badge/agent--skills-10-blue.svg)](#)

一份"看到就想收藏"的清单，值得先问三个问题：仓库真的存在吗？星标是真的吗？装了到底能干什么？

这份 README 把 10 个仓库逐个核对过（星标 / fork 数据抓取于 2026-12-04），附上每个仓库的真实能力、官方安装命令和实际会踩到的坑。

> 网页版（可筛选、命令一键复制）：https://4mndcw4kxc261.doubao.link/app/app_17k986ju1kn

> 一句话结论：**除 DeepTutor 有独立桌面版，其余 9 个都是 Claude Code / Codex / Cursor 的 Skill**。省下的是学费，不是家长陪读的时间。

---

## 清单速览

| # | 项目 | 仓库 | 星标 | 一句话是什么 | 许可证 |
|---|---|---|---|---|---|
| 1 | DeepTutor | [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) | 65.4k | 港大开源"终身家教"，教材灌库 + 按掌握度出题，有桌面版 | Apache-2.0 |
| 2 | book-to-skill | [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | 39.6k | 技术书 PDF 拆成按章加载的 skill | 未标注 |
| 3 | codebase-to-course | [zarazhangrui/codebase-to-course](https://github.com/zarazhangrui/codebase-to-course) | 5.8k | 代码仓库 → 带动画的单页交互课程 | 未标注 |
| 4 | HelloAgents | [jjyaoao/HelloAgents](https://github.com/jjyaoao/HelloAgents) | 3.45k | 《Hello-Agents》教材配套框架 | 未标注 |
| 5 | learning-opportunities | [DrCatHicks/learning-opportunities](https://github.com/DrCatHicks/learning-opportunities) | 2.6k | 写完代码/学完内容即插间隔重复练习 | 未标注 |
| 6 | ELI5 | [DreambigOu/ELI5](https://github.com/DreambigOu/ELI5) | 2.2k | 按年龄/年级/职业自动换语气讲原理 | 未标注 |
| 7 | free-ai-courses | [carlvellotti/free-ai-courses](https://github.com/carlvellotti/free-ai-courses) | 2.2k | 8 门在 AI 对话框里上的互动实战课 | CC BY-NC-ND 4.0 |
| 8 | second-brain-os | [undefined-ui/second-brain-os](https://github.com/undefined-ui/second-brain-os) | 1.6k | AI 工程路线图 + 第二大脑项目 + 18 个 Skill | MIT |
| 9 | learn-from-materials | [dmoshehun-prog/learn-from-materials](https://github.com/dmoshehun-prog/learn-from-materials) | 1.5k | 教材/PDF → 带溯源的学习页与测验 | 未标注 |
| 10 | tutor-skills | [bevibing/tutor-skills](https://github.com/bevibing/tutor-skills) | 1.4k | 资料转 Obsidian 复习库，每轮自动出 4 题 | 未标注 |

---

## 按需求挑，别全装

**只想要"讲明白"** → ELI5（换语气讲原理）+ DeepTutor（建教材库、按薄弱点出题）

**有课件要备考复习** → learn-from-materials（课件转带溯源的学习页）+ tutor-skills（Obsidian 复习库自动出题打分）

**想学编程 / AI** → codebase-to-course（仓库变交互课程）+ second-brain-os（完整工程路线图）

---

## 安装命令

```bash
# 1. 技术书拆成按章调用的 skill
npx skills add virgiliojr94/book-to-skill
/book-to-skill 你的书.pdf

# 2. 资料转 Obsidian 复习库（README 原命令）
npx skills add RoundTable02/tutor-skills

# 3. ELI5：按年龄换语气
git clone https://github.com/DreambigOu/ELI5.git
cp -r ELI5/skills/eli5 ~/.claude/skills/eli5

# 4. 学完立刻出间隔重复练习（Claude Code 内执行）
/plugin marketplace add https://github.com/DrCatHicks/learning-opportunities.git
/plugin install learning-opportunities@learning-opportunities

# 5. DeepTutor：桌面版直接下安装包，或 Docker 一行
docker run --rm --name deeptutor \
  -p 127.0.0.1:3782:3782 \
  -v deeptutor-data:/app/data \
  ghcr.io/hkuds/deeptutor:latest

# 6. free-ai-courses：8 门课任选
npm i -g fullstackpm
fspm onboard
fspm get claude-code-for-pms
```

---

## 五个坑

1. **它们不是给孩子用的 App。** 需要家长先有一个能跑 Skill 的 AI 客户端，孩子坐在旁边、由你操作。DeepTutor 除外。
2. **星标高 ≠ 你用得上。** book-to-skill 只对"有正版技术书、想按章查"的人有用；learning-opportunities 服务的是写代码的人。
3. **HelloAgents 别搞错。** 3.45k★ 是 jjyaoao/HelloAgents（配套框架），教材本体是 datawhalechina/hello-agents（87.8k★）。
4. **许可证不统一。** 本仓库的清单文本是 MIT；但被收录的项目各有其协议：free-ai-courses 是 CC BY-NC-ND（禁商用禁改），DeepTutor 是 Apache-2.0，有几个仓库根目录没有 LICENSE，自用无碍，二次分发先看原仓库协议。
5. **三个已经停更。** codebase-to-course（2026-03）、ELI5（2026-03）、tutor-skills（2026-02）之后无新提交，装前先翻 issue。

---

## 贡献

发现新仓库、星标变化、安装命令失效或踩坑补充，欢迎开 Issue / PR。收录标准只有一条：**真实存在、能装、能说清它替你干了什么**。

---

数据抓取：2026-12-04，GitHub 实时接口。安装命令逐条取自各仓库 README，未做改写。
