# codex-ace-loop

这是一个面向 Codex CLI 的 Skill，用来把长任务/复杂任务强制收敛到 **Run → Verify → Reflect → Learn** 的迭代闭环：每轮做小步可验证的改动，记录证据，把证据沉淀成可复用的“技能”，并在后续迭代自动注入；同时基于 git commit 做简单的“停转（stall）检测”。

## 仓库内容

- `skills/public/codex-ace-loop/SKILL.md`：Skill 源文件
- `skills/public/codex-ace-loop/references/`：Skill 引用的模板
- `dist/codex-ace-loop.skill`：已打包的 Skill（zip）
- `ACE_Codex_Loop_Report.md` / `ACE_Codex_Loop_Report.html`：背景笔记/梳理材料

## 安装

### 方式 A：安装已打包的 `.skill`

```bash
mkdir -p ~/.codex/skills
unzip -o dist/codex-ace-loop.skill -d ~/.codex/skills
```

### 方式 B：从源文件安装

```bash
mkdir -p ~/.codex/skills/codex-ace-loop
cp -r skills/public/codex-ace-loop/* ~/.codex/skills/codex-ace-loop/
```

如果你的 Codex 环境使用的 skills 目录不是 `~/.codex/skills`，把 `codex-ace-loop/` 拷贝到对应目录即可。

## 使用（Skill 会做什么）

在 Codex 会话里按名称启用（例如：“使用 `codex-ace-loop` skill”）。

启用后，它会引导 agent：

1. 初始化本地工作目录结构（每个任务一次）
2. 以“小步可验证”的方式推进（一次一件事）
3. 收集验证证据（测试/构建/lint 输出等）
4. 把证据提炼成 1–5 条“原子技能”（imperative command）
5. 将技能持久化到 skillbook，并在下一轮注入最相关的策略
6. 达到停转阈值则停止（默认：连续 4 轮没有“有意义的提交”）

## 在你的工作仓库中会创建的文件/目录

- `.agent/`：临时工作区（计划、笔记、假设、checklist）
- `.data/skillbooks/skillbook.json`：结构化 skillbook（持久化）
- `.data/skillbooks/skillbook.md`：可读版 skillbook
- `.data/logs/ace-loop/`：每轮总结日志（可选）

如果你不希望这些内容进入版本库，可以把 `.agent/` 和 `.data/` 加到 `.gitignore`。

## 前置假设

- 当前工作目录是一个 git 仓库（用于 stall detection）；必要时先 `git init`。
- 工作流推荐频繁的小提交（便于检测“是否有进展”）。

## 重新打包（生成 `dist/codex-ace-loop.skill`）

```bash
mkdir -p dist
( cd skills/public && zip -r ../../dist/codex-ace-loop.skill codex-ace-loop )
unzip -l dist/codex-ace-loop.skill
```

