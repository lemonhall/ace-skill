# 把 AI Coding 变成可控工程：从 ACE 到 Codex Skill 的 Run→Verify→Reflect→Learn 闭环

项目地址：https://github.com/lemonhall/ace-skill

很多人用 AI 写代码都会遇到同一个问题：模型“会写”，但不一定“能做完”。它可能：

- 一次性改太多，无法验证；
- 遇到失败就换方向，越修越乱；
- 只给建议不给落地；
- 反复兜圈子，最后消耗掉你的耐心。

这篇文章讲清楚一件事：**如何把 AI Coding 这件事，从“灵感写作”变成“工程闭环”**——以及我们是如何把原项目 ACE 里的学习循环，抽成一个可以直接装进 Codex CLI 的 Skill（`codex-ace-loop`）。

---

## 1. 原项目 ACE：把“反思”做成可复用的技能

在 ACE 的世界观里，模型不是每次都从零开始。它会把每轮执行后的“证据”，提炼成**可复用的策略（skills）**，并在下一轮任务开始时把最相关的策略“注入”进去。

你可以把它理解成一句话：

> **每一轮都要留下“可重复执行的经验”，而不是一句“下次注意”。**

在 ACE 原项目（不是本仓库）里，这套机制通常由三个角色协作：

- **Agent**：负责执行任务（写代码/改文件/给出方案）。
- **Reflector**：负责“基于证据的复盘”（什么成功/失败？证据是什么？根因是什么？）。
- **SkillManager**：负责把复盘结果变成“原子技能”，并决定如何更新 skillbook。

对应的核心提示词（prompt）也围绕这三者展开。在 `ACE_Codex_Loop_Report.md` 中，我们把它总结为：**Agent/Reflector/SkillManager 三段式提示词 + 结构化输出约束（schema）**。

---

## 2. 核心原理：为什么必须是“增量更新”，而不是“重写整本提示词”

ACE 的 skillbook 不是每次“全文重写”。相反，它更像一个可审计的增量数据库：每次只做一个小的更新操作，比如：

- `ADD`：新增一条真正新含义的技能
- `UPDATE`：修改已有技能（优先于新增，避免同义重复）
- `TAG`：给技能打效果标签（helpful/neutral/harmful）
- `REMOVE`：移除重复或长期有害的技能

这么做的原因很现实：大模型有“越写越短、越写越丢细节”的倾向（报告里称为 *brevity bias*）。如果你每轮都重写整本提示词，skillbook 往往会越来越“像鸡汤”，越来越不可执行。

ACE 的要求是：**技能必须是 imperative command（命令句），且足够原子（一个技能只讲一个概念）**。例如：

- ✅ “优先跑被改动模块的定向测试，再跑全量测试”
- ❌ “注意测试要写好一点”

---

## 3. 从 ACE 到 Claude Code Loop：为什么它能“跑到做完”

在 ACE 的一个典型落地形态里（报告里称为 Claude Code Loop），它把“执行”和“学习”拆开：

- **执行端**：负责真的去改仓库、跑命令、产出结果（例如 Claude Code CLI）。
- **学习端**：负责读取证据、做反思、更新 skillbook（通常需要 API 调用）。

为了避免模型无休止自转，还会加入一个非常工程化的机制：**stall detection（停转检测）**。

简单说就是：

> **如果连续多轮没有“有意义的提交/进展”，就停止并输出下一步建议。**

这点对长任务尤其重要：你不想让 AI 在一个错误假设上循环 100 次。

---

## 4. 新项目 ace-skill：把“循环”抽成 Codex CLI 的 Skill

有了上面的理解，接下来就是这次抽取的核心：**把 ACE 的 Run→Reflect→Learn 机制，抽成一个 Codex 能直接使用的 Skill**。

也就是说：

- ACE 原项目更像“框架/系统”（包含多角色、环境评估、更新管线、集成等）。
- 本项目 `ace-skill` 更像“可移植的工作流封装”：把最关键的循环协议固定下来，让 Codex 也能按这个节奏工作。

本仓库的内容非常刻意地保持轻量（见 `README.md` / `README_zh_cn.md`）：

- `skills/public/codex-ace-loop/SKILL.md`：核心 Skill（协议本体）
- `skills/public/codex-ace-loop/references/`：反思模板、skillbook 格式参考
- `dist/codex-ace-loop.skill`：可直接安装的打包文件

---

## 5. 提示词（Prompt）在这里具体长什么样？

这里有两层“提示词”：

### 5.1 ACE 原项目里的“三角色提示词”

在 ACE 里，Agent/Reflector/SkillManager 各司其职：

- Agent：执行 + 受 skillbook 约束（引用 skill ID、步骤化、输出结构化）
- Reflector：必须引用证据（错误字符串/测试名/日志片段），给出根因与最小修复
- SkillManager：把 learnings 变成可执行、可去重、可更新的技能条目

如果你想快速理解它们在工程上意味着什么：**就是把“反思”从主观感受，变成基于证据的结构化输入，再变成可复用的命令句。**

### 5.2 本项目里的“一份 Skill 协议提示词”

在 Codex 侧，我们把它收敛成一个可执行协议（见 `skills/public/codex-ace-loop/SKILL.md`）：

1. Initialize：确保 git repo、准备 `.agent/`/`.data/skillbooks/`
2. Inject：从 skillbook 里抽取最相关策略注入本轮
3. Execute：小步改动 + 频繁提交
4. Verify：用命令输出作为证据
5. Reflect：用模板把证据变成 1–5 条原子技能
6. Learn：用增量操作更新 skillbook
7. Decide：完成就停；停转就停并给出建议

这份协议的价值在于：**它不依赖你把 ACE 框架整套搬进来，也能把工作方式“强约束”到可验证的节奏。**

---

## 6. 如何安装与运行（Codex CLI）

### 6.1 获取项目

```bash
git clone https://github.com/lemonhall/ace-skill
cd ace-skill
```

### 6.2 安装 Skill（两种方式）

方式 A：安装已打包的 `.skill`（推荐）

```bash
mkdir -p ~/.codex/skills
unzip -o dist/codex-ace-loop.skill -d ~/.codex/skills
```

方式 B：从源文件安装

```bash
mkdir -p ~/.codex/skills/codex-ace-loop
cp -r skills/public/codex-ace-loop/* ~/.codex/skills/codex-ace-loop/
```

> 如果你的 Codex 环境使用的 skills 目录不是 `~/.codex/skills`，把 `codex-ace-loop/` 拷贝到对应目录即可。

### 6.3 在 Codex 会话里启用

在 Codex 对话中直接要求启用该 Skill（例如：“使用 `codex-ace-loop` skill 跑这个任务”）。启用后，agent 会按协议推进每一轮：小步执行 → 验证 → 反思 → 写入 skillbook → 下一轮注入。

### 6.4 它会在你的工作仓库里生成什么？

这点在 `README.md`/`README_zh_cn.md` 里也写了，核心是：

- `.agent/`：临时工作区（计划、假设、checklist）
- `.data/skillbooks/skillbook.json`：结构化 skillbook（持久化）
- `.data/skillbooks/skillbook.md`：可读版 skillbook
- `.data/logs/ace-loop/`：每轮日志（可选）

如果你不希望这些进入版本库，把它们加入 `.gitignore` 即可。

---

## 7. 一轮迭代应该长什么样？（建议照着做）

下面是一个“最小闭环”的示例节奏——你会发现它非常像人在带新人做 code review：

1. **定义本轮目标**：只做一件能验证的事（例如“修复一个测试失败”）
2. **执行最小改动**：只改与目标相关的文件
3. **跑验证命令**：把命令和输出当作证据保存下来
4. **用模板复盘**：`skills/public/codex-ace-loop/references/reflection-template.md`
5. **沉淀 1–5 条技能**：命令句、原子、可复用
6. **写入 skillbook 并注入下一轮**

你最终得到的不是“这次修好了”，而是：

> **下次遇到同类问题，模型会先使用那条已验证有效的策略。**

---

## 8. 这套东西适合用在什么地方？

强烈推荐用在：

- 大型重构、跨模块联动改动
- 依赖测试/构建结果驱动的任务（证据充分）
- 你希望 AI “持续推进直到完成”的长任务

不太适合用在：

- 一次性小改（比如改个文案/小函数），闭环成本可能大于收益
- 没有任何可验证手段（没有测试、没有可跑命令、也没有可观测输出）的项目

---

## 9. 结语：把“会写代码”升级成“会交付”

如果只把 AI 当作“代码生成器”，你会得到很多片段；如果把它当作“工程执行者”，你需要的是可验证的节奏和可复用的学习机制。

`ace-skill` 做的就是这件事：把 ACE 的核心思想抽取出来，变成 Codex CLI 能直接使用的 Skill，让“Run→Verify→Reflect→Learn”成为默认工作方式。

项目地址：https://github.com/lemonhall/ace-skill

