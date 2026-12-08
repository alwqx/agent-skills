---
name: code-review
description: 对当前开发分支相对基线分支（默认 main）的代码改动执行高质量代码审查，输出按严重级别分组的结构化 review 结果；当存在对应且同步的 GitHub PR 且允许评论时，将 review 结果发布到 GitHub PR comment 中。用户调用 /code-review、$code-review 或 /skill:code-review，或明确要求审查当前分支改动并评论到 PR 时使用；不用于修改代码、提交更改或合并 PR。
disable-model-invocation: true
---

# Code Review

对当前开发分支相对基线分支（默认 `main`）的代码改动进行全面、高信号的代码审查，输出结构化结论；在条件满足时（存在对应 GitHub PR、代码已同步、`gh` 可用且未禁止外发）将审查结果以评论形式发布到对应 GitHub PR。本技能只读审查，不修改业务代码、不提交 commit、不审批或合并 PR。

## 执行前检查

1. **确定当前分支与基线分支**：
   - 查看 `git branch --show-current`、`git status --short` 与 `git remote -v`。
   - 基线分支默认为 `main`（若存在对应 GitHub PR，优先核对其 `baseRefName`；若用户显式指定基线分支则以用户指定为准）。
   - 若当前处于 `main` / 默认分支或 detached HEAD 且用户未指定目标分支或 PR，停止并请用户说明要审查的分支或 PR。
2. **获取准确的变更范围**：
   - 若存在远端，执行 `git fetch <remote> <base>` 获取最新基线引用（如 `<remote>/main`），避免使用过期的本地 `main`。
   - 使用三点差异获取当前分支自身引入的改动（不混入 `main` 上游的新增改动）：
     ```bash
     git log --oneline <base-ref>..HEAD
     git diff --stat <base-ref>...HEAD
     git diff <base-ref>...HEAD
     ```
   - 若存在未提交改动（`git status --short` 非空），记录并明确区分已提交变更与未提交改动；未确认前不将其当作远端 PR 的一部分。
   - 若相对基线分支无任何代码改动，说明无需 review 并停止。
3. **阅读仓库约定**：快速检查仓库根目录的 `AGENTS.md`、`CLAUDE.md` 或相关规范文档（如存在），确保 review 标准贴合项目约束。

## 审查重点

结合改动文件的完整上下文（必要时读取关联定义、调用方与测试文件，避免仅凭 diff 片段误判），聚焦高信号问题：

1. **正确性与边界条件**：逻辑错误、空值/边界处理、错误处理与资源释放、并发竞态、状态不一致、数据丢失或回归风险。
2. **安全与权限**：注入风险、鉴权与越权漏洞、敏感信息泄露、不安全的外部输入或默认配置。
3. **架构与可维护性**：模块边界破坏、接口/数据格式兼容性问题、隐藏副作用、过度复杂或不必要的破坏性重构。
4. **测试与可验证性**：关键新增或修改行为是否缺少测试覆盖，或现有测试是否脆弱/失真。

避免无意义的格式挑刺（nitpick）；除非风格问题实质影响可读性或正确性，否则不作为主要问题列出。必要时可运行只读/无副作用的检查命令（如单测、lint、typecheck）辅助验证，不得修改仓库文件。

## 输出 Review 结果

按以下结构清晰输出审查结果（语言默认与用户对话或 PR 保持一致）：

1. **Verdict（总体结论）**：`Approve` / `Approve with minor notes` / `Request changes`
2. **Summary（改动概览）**：简要说明分支名、对比基线、核心改动范围与整体质量评价。
3. **Findings（问题清单）**：按 `Critical`、`High`、`Medium`、`Low` 分组；每条包含：
   - 代码位置：`path/to/file:line`
   - 问题描述与具体风险
   - 明确的修复方向或建议
   - 若无明显问题，明确说明「未发现阻塞性问题」。
4. **Verification & Open Questions（验证情况与待确认项）**：列出已检查的改动范围、是否执行了测试/静态检查，以及需要作者确认的前提或假设。

## 发布到 GitHub PR Comment（条件允许时）

完成并输出 review 结果后，检查是否可以将结果添加到对应的 GitHub PR 评论中：

1. **检查 PR 与工具条件**：
   - 检查 `gh` CLI 是否可用且已认证。
   - 通过 `gh pr view --json number,url,state,headRefName,headRefOid,baseRefName`（或 `gh pr list --head <branch> --state open --json ...`）查找当前分支对应的开放 PR。
   - 若当前分支没有开放的 GitHub PR、`gh` 不可用/未认证、或用户明确要求「仅本地输出，不评论 PR」，则**跳过发布**并在输出中说明原因（不影响本地 review 交付）。
2. **校验本地与远端 PR 一致性**：
   - 核对本地审查的 `HEAD` SHA 与 PR 的 `headRefOid` 一致，且本次审查未依赖尚未推送的本地改动。
   - 若本地存在未推送提交或未提交改动导致审查内容与远端 PR 不一致，**暂不直接评论**，提醒用户推送后再发，或询问是否仅针对远端 PR diff 发布评论。
3. **发布 PR 评论**：
   - 将格式化好的 review 正文写入临时文件（位于任务工作目录或系统临时目录，**绝不写入或残留在目标 Git 仓库中**），使用 `gh pr comment` 发布：
     ```bash
     gh pr comment <pr-number> --body-file <review-body-file>
     ```
   - 使用普通 PR 评论（`gh pr comment`）而非 `gh pr review --approve`，避免作者自审报错或误触自动审批；不合并 PR。
   - 评论发布完成后删除临时文件，并在最终回复中附上 PR 评论链接。

## 约束

- 严格只读审查：不修改业务代码、不创建或改写 git 提交、不执行 `git push`、不合并 PR。
- 不在目标仓库目录内残留任何临时文件或未跟踪文件。
- 所有发现必须有实际代码位置与证据支撑，不编造未阅读到的文件或行号。
