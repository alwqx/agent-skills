---
name: post-merge
description: PR 合并后清理对应的远程分支、本地开发 worktree 和本地开发分支，并保留清理前的安全校验与原 HEAD SHA 记录。用户调用 /post-merge、$post-merge 或 /skill:post-merge，或明确要求在 PR 合并后清理分支与 worktree 时使用；不用于合并 PR、压缩提交或删除默认/未合并分支。
disable-model-invocation: true
---

# Post-Merge Cleanup

在确认 PR 已合并后，按安全顺序清理对应的远程分支、本地开发 worktree 和本地开发分支，并记录原本地 HEAD SHA 以便必要时恢复。本技能不负责合并 PR、压缩提交或清理未合并的分支。

## 执行前检查

1. **确定目标分支与 worktree**：优先使用用户显式指定的分支名、PR 编号/链接或 worktree 路径；未指定时检查 `git rev-parse --show-toplevel`、`git branch --show-current` 与 `git worktree list --porcelain` 识别当前开发分支及所在工作树。
2. **确定远端与默认分支**：优先使用当前分支跟踪的远端，否则使用实际存在的 `origin`；通过 `git symbolic-ref refs/remotes/<remote>/HEAD` 确定默认分支，无法解析时检查远端配置及本地 `main` / `master`。仍不明确时询问用户。
3. **保护分支检查**：若目标为 detached HEAD（且未另行指定目标分支）、默认分支、`main`、`master` 或仓库受保护的发布分支，立即停止并说明原因，绝不执行删除。
4. **确认 PR 已合并**：
   - 先执行 `git fetch <remote> --prune` 同步远端引用，并记录目标分支当前的本地 HEAD SHA。
   - 若 `gh` 可用且仓库存在 GitHub 远端，查询对应 PR 状态（如 `gh pr view <pr-or-branch> --json number,state,mergedAt,headRefName,headRefOid,baseRefName,url` 或 `gh pr list --head <branch> --state all --json ...`）：
     - 仅当 PR 状态为 `MERGED` 时视为已合并。
     - 核对本地分支 HEAD 及远端分支当前 SHA 与 PR 的 `headRefOid`；若本地或远端存在 PR 合并后新增且未并入默认分支的提交，停止并向用户说明，不擅自删除。
   - 若 `gh` 不可用或没有对应 PR 记录，使用 `git merge-base --is-ancestor <branch> <remote>/<base>` 验证是否已合入默认分支；仍无法确认已合并时，停止并请用户明确确认，不默认强制删除。
5. **检查工作区干净**：对目标分支对应的 worktree（或当前工作区）执行 `git -C <path> status --short`（包含未跟踪文件）。若存在未提交改动、暂存改动或未跟踪文件，停止并列出清单交由用户决定，不擅自 `git stash`、丢弃改动或强制移除 worktree。

## 清理步骤

用户显式调用 `/post-merge`、`$post-merge`、`/skill:post-merge` 或明确要求执行 PR 合并后清理，且上述执行前检查全部通过时，默认授权按以下顺序执行清理；若用户明确要求跳过某一项（例如仅删本地、保留远端或保留 worktree），遵守该限制。

### 1. 删除远程分支

1. 执行 `git ls-remote --heads <remote> <branch>` 检查远端分支是否仍存在。
2. 若远端分支已不存在（例如仓库开启了 PR 合并后自动删除头分支），记录为「远端已不存在，无需删除」，继续后续步骤。
3. 若远端分支仍存在，确认远端 SHA 与已合并 PR 的 `headRefOid`（或已验证合入默认分支的提交）一致；若远端出现了新的未合并提交，停止并报告，避免误删他人更新。
4. 仅针对目标仓库对应远端执行 `git push <remote> --delete <branch>`（除非用户明确要求，不删除外部 fork 上的分支），随后执行 `git fetch <remote> --prune` 清理失效的远端跟踪引用。

### 2. 删除本地开发 worktree

> 必须先移除占用目标分支的 linked worktree，再删除该本地分支，否则 `git branch -d/-D` 会因分支被 worktree 占用而失败。

1. 解析 `git worktree list --porcelain`，区分主工作树（首个工作树条目，`.git` 为目录）与挂载目标分支的独立开发 worktree（`.git` 为文件）。
2. **当目标分支位于独立开发 worktree 时**：
   - 若当前 shell 所在目录位于待删除的 worktree 内，先切换工作目录到主工作树（或全程通过 `git -C <main-worktree>` 执行），避免删除当前目录导致命令异常。
   - 再次确认该 worktree 工作区干净且未处于 locked 状态后，执行：
     ```bash
     git -C <main-worktree> worktree remove <worktree-path>
     ```
   - 不使用 `--force` 强删脏目录；若残留过期记录，执行 `git -C <main-worktree> worktree prune`。
3. **当目标分支检出在主工作树中（无独立 worktree）时**：
   - 绝不对主工作树执行 `git worktree remove`。
   - 确认主工作区干净后，切回默认分支 `git checkout <base>`；若可安全快进，可执行 `git pull --ff-only <remote> <base>` 同步最新默认分支，并在报告中说明无独立开发 worktree。

### 3. 删除本地开发分支

1. 若本地已不存在 `<branch>`，记录为「本地分支已不存在，无需删除」。
2. 优先执行安全删除：
   ```bash
   git -C <main-worktree> branch -d <branch>
   ```
3. 若仓库采用 Squash Merge 或 Rebase Merge 导致 `git branch -d` 提示分支未合并，但在执行前检查中已确认 PR 状态为 `MERGED` 且本地 HEAD 与已合并 PR 一致（无合并后新增提交），则改用：
   ```bash
   git -C <main-worktree> branch -D <branch>
   ```
   并在最终结果中给出原 HEAD SHA，便于需要时通过 `git checkout -b <branch> <sha>` 恢复。

## 约束与异常处理

- 任一步骤出现权限失败、网络异常、worktree 被锁定或存在未合并提交时，立即停止后续相关删除动作，完整报告已完成项、失败原因与当前状态。
- 不使用 `git stash`、`git reset --hard` 或未经用户明确同意的 `git worktree remove --force`。
- 不创建备份分支，通过报告中记录的原本地 HEAD SHA 提供可恢复依据。

## 结果报告

清理结束后简要输出以下信息：

- PR 信息（编号/链接/合并状态，如有）、目标分支名与原本地 HEAD SHA
- 远程分支清理结果（已删除 / 远端已不存在 / 已跳过）
- 本地开发 worktree 清理结果（已删除路径 / 无独立 worktree / 已跳过）
- 本地开发分支清理结果（已删除及方式 `-d` 或 `-D` / 本地已不存在 / 已跳过）
- 当前所在目录与分支状态，以及任何未完成或需用户处理的事项
