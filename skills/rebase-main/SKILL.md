---
name: rebase-main
description: 在开发分支上将多个提交压缩为一个精简提交，拉取最新 main 并执行 git rebase main（干净解决冲突、不带入非本分支代码、git rebase --continue），确认本分支单提交位于最新 main 之上后安全强推远端分支。用户调用 /rebase-main、$rebase-main 或 /skill:rebase-main，或明确要求压缩并变基到最新 main 后推送时使用；不用于在 main/默认分支改写历史或合并 PR。
disable-model-invocation: true
---

# Rebase Main

在开发分支上先将本分支多个提交压缩为一个精简提交，再同步最新 `main` 代码并执行 `git rebase`，干净解决冲突后确认本分支仅包含自身的单个最新提交，最后安全强推到远端分支。本技能不负责合并 PR，也绝不在 `main` 或默认分支上改写历史。

## 执行前检查

1. **检查工作区与当前分支**：查看 `git status --short`、`git branch --show-current` 和 `git remote -v`。工作区与暂存区必须完全干净（含未跟踪文件）；若有未提交改动，停止并列出文件由用户决定，不擅自 `git stash` 或丢弃改动。
2. **保护分支检查**：若处于 detached HEAD、`main`、`master` 或仓库默认分支，立即停止并说明原因。绝不在默认/受保护分支上执行 reset、rebase 或强推。
3. **确定远端与主分支**：
   - 远端优先级：当前分支已配置的跟踪远端 → 名为 `github` 的远端（若存在） → `origin`；存在多个远端且无法确定时先询问用户。
   - 主分支默认为 `main`；若仓库默认分支不是 `main`（通过 `git symbolic-ref refs/remotes/<remote>/HEAD` 确认），向用户确认后再继续。
4. **记录恢复点与远端基准**：
   - 记录当前开发分支的原 `HEAD` SHA（不创建备份分支，依靠原 SHA 保持可恢复）。
   - 执行 `git fetch <remote>`；若远端已存在同名开发分支，记录其当前远端 SHA，并确认远端提交是本地原 `HEAD` 的祖先。若远端存在本地未包含的新提交，立即停止并报告，不通过强推覆盖他人更新。

## 执行步骤

用户显式调用 `/rebase-main`、`$rebase-main`、`/skill:rebase-main` 或明确要求压缩提交并 rebase 到最新 `main` 后推送，且上述检查全部通过时，按以下 6 步顺序执行；若用户要求暂不推送，执行到第 5 步即可。

### 1. 压缩本分支多个提交为一个精简提交

1. 通过 `git merge-base HEAD <remote>/main`（无远端引用时使用本地 `main`）确定当前分支的分叉点，记录提交列表与完整差异 `git diff <merge-base>..HEAD`。
2. 若分叉点到 `HEAD` 没有提交，停止并说明当前分支无待整理提交。
3. 若已有且仅有 1 个提交，核对其 commit message 是否精简准确（必要时按仓库约定微调），直接进入下一步。
4. 若存在多个提交：
   - 执行 `git reset --soft <merge-base>`（必须使用 `--soft`，严禁 `--hard`），保留完整最终变更在暂存区。
   - 复核 `git diff --cached` 与压缩前完整差异一致，不夹带无关文件。
   - 遵循仓库提交规范（如 `AGENTS.md`、`CLAUDE.md` 或 Conventional Commits），编写**精简、准确概括全部变更**的 commit message，不拼接琐碎的修补过程日志，执行 `git commit`。
   - 核对新提交与原 `HEAD` 的代码树一致（`git diff <orig-HEAD>..HEAD` 为空）。

### 2. 拉取最新主分支 `main` 代码

1. 从远端获取最新主分支：`git fetch <remote> main`。
2. 同步本地 `main` 引用：
   - 若本地 `main` 未被其他 worktree 检出，可执行快进更新：`git fetch <remote> main:main`（仅快进，不使用强制 `+` 覆盖）。
   - 若本地 `main` 已检出在主工作树或其他 worktree 中，在确认该 worktree 工作区干净的前提下执行 `git -C <main-worktree> pull --ff-only <remote> main`；若该工作树不干净，不改动该工作树，后续直接基于 `<remote>/main` 执行 rebase 并在报告中说明。

### 3. 在开发分支上执行 `git rebase` 并干净解决冲突

1. 在当前开发分支执行 `git rebase <remote>/main`（若本地 `main` 已同步至 `<remote>/main`，等价于 `git rebase main`）。
2. 若出现冲突：
   - 使用 `git status --short` 列出全部冲突文件，结合最新 `<remote>/main` 的变更与本分支压缩提交的意图（`git show <squashed-SHA>`）逐个分析冲突块。
   - 解决冲突时**必须同时保留 `main` 的最新代码与本分支应有的改动，确保 rebase 干净，绝不误带入非本分支的代码，也不意外回退 `main` 的新提交**。
   - 若冲突涉及不明确的业务逻辑取舍，不凭空猜测，暂停并向用户说明冲突点与处理建议。
   - 检查所有已解决文件无残留冲突标记（`git diff --check`，无 `<<<<<<<` / `=======` / `>>>>>>>`）。
   - 仅暂存已解决的冲突文件（`git add <resolved-files>`），不使用 `git add -A` 混入未跟踪文件。

### 4. 完成 `git rebase --continue`

1. 冲突解决并暂存后，执行：
   ```bash
   GIT_EDITOR=true git rebase --continue
   ```
   （若需同步修正 commit message 以准确反映解决冲突后的最终变更，再补充修订）。
2. 若仍有后续提交冲突，重复步骤 3-4 直至 rebase 完全结束；若需要放弃并回退，可使用 `git rebase --abort`。

### 5. 验证本分支 commit 为基于最新 `main` 的单个最新提交

在推送前必须逐项验证：
1. **线性且最新**：确认 `<remote>/main` 是当前 `HEAD` 的直接父提交（`git rev-parse HEAD^` 等于 `git rev-parse <remote>/main`，且 `git rev-list --count <remote>/main..HEAD` 为 `1`）。
2. **变更干净**：查看 `git log -n 2 --oneline` 与 `git diff --stat <remote>/main..HEAD`，确认仅包含本分支应改的文件与改动，没有混入非本分支代码、临时文件或意外回退；确认 `git status --short` 为空。
3. **冲突后验证**：若步骤 3 发生过冲突解决，按项目情况运行相关构建/类型检查/单测确认无破坏；检查失败时停止推送并报告现状与原 `HEAD` SHA。

### 6. 强推到远端分支

1. 若该开发分支此前未推送过，执行普通推送：
   ```bash
   git push -u <remote> HEAD:refs/heads/<branch>
   ```
2. 若该开发分支此前已推送过，优先使用执行前记录的明确远端 SHA 执行带保护的强推（效果等同对当前开发分支的 `git push -f <remote>`，但可防止覆盖他人刚推上去的新提交）：
   ```bash
   git push --force-with-lease=refs/heads/<branch>:<记录的远端SHA> <remote> HEAD:refs/heads/<branch>
   ```
   - 若 lease 校验失败，停止并报告远端分支在操作期间已被更新，不刷新 SHA 自动重试覆盖，也不在未获确认时降级为裸 `git push -f`。
   - 若仓库配置了名为 `github` 的远端，`<remote>` 即为 `github`。

## 约束与异常处理

- 严禁在 `main` / `master` / 默认分支上执行压缩、rebase 或强推。
- 不使用 `git stash`、`git reset --hard` 或无约束的 `git add -A`。
- 不创建备份分支；任何异常中断时必须报告当前 git 状态、失败原因与原 `HEAD` SHA，方便用户恢复。

## 结果报告

操作完成后简要输出：
- 开发分支名、远端名称与最新 `main` SHA
- 压缩前提交数量 → 压缩后单提交信息、原 `HEAD` SHA 与新 `HEAD` SHA
- 是否发生冲突、解决的文件清单及验证结果
- 远端推送状态（已推送到 `<remote>/<branch>` / 已跳过）及任何待处理事项
