# 新仓库 GitHub 治理安装任务

请直接为当前 GitHub Team 私有仓库安装下面的轻量治理基线。它面向 1–5 人团队；目标是防误操作和统一 PR 分类，不增加人工等待。

## 边界

- 只修改当前仓库及其 GitHub repository settings；不要修改组织级设置或其他仓库。
- 先检查现有代码、CI、默认分支和未提交改动；保留并兼容已有配置，不覆盖无关内容。
- 不复制其他项目的 VERSION、CHANGELOG、发布、部署、金融风险或语言栈规则。
- 不启用 required reviewer、CODEOWNERS 审批、签名提交、linear history、merge queue、strict/up-to-date checks 或付费安全门禁。
- 若 `gh auth status --hostname github.com` 失败，停止 GitHub 端修改并请用户重新登录；不要索取、打印或保存 token。

## 五种 lane

每个普通 PR 必须且只能属于一种：

| Lane | 用途 | 分支示例 |
| --- | --- | --- |
| `feat` | 新能力或行为扩展 | `feat/passkey-login` |
| `fix` | bug、回归或安全修复 | `fix/login-timeout` |
| `refactor` | 不改变外部行为的重构 | `refactor/auth-boundary` |
| `docs` | 仅文档、示例和说明 | `docs/local-setup` |
| `chore` | 依赖、CI、构建、工具和仓库维护 | `chore/node-version` |

`breaking change / deprecation` 是额外风险标记，不是第六种 lane。

## 需要创建或整合的文件

1. `.github/pull_request_template.md`
   - `## Lane` 下包含上述五个 checkbox。
   - 包含可选的 `Breaking change or deprecation` checkbox。
   - 包含 `Summary` 与 `Verification`。

2. lane policy workflow 与实现
   - 在 PR 的 `opened`、`edited`、`reopened`、`synchronize`、`ready_for_review` 事件运行。
   - workflow/job 采用固定、稳定的 job 名 `lane-consistency`。
   - 权限仅为 `contents: read`、`pull-requests: read`。
   - 验证分支格式为 `<lane>/<short-topic>`。
   - 验证 PR 模板恰好勾选一个 lane，且与分支前缀一致。
   - `docs/*` 只允许文档路径，例如 `docs/**`、`README*`、`CONTRIBUTING*`、`CHANGELOG*`、`LICENSE*`、`SECURITY.md`、`CODE_OF_CONDUCT.md`；不得修改产品源代码。
   - 若支持 Dependabot，只有 actor 为 `dependabot[bot]` 且分支为 `dependabot/**` 时映射为 `chore`，并限制为依赖清单、lockfile 与 workflow/action 文件。
   - 为解析和路径判定逻辑添加轻量测试，至少覆盖：五种合法 lane、零选/多选、前缀不一致、非法前缀、docs 越界和伪造 Dependabot。

3. CI workflow
   - 检查现有语言、包管理器和项目脚本后复用真实的 lint、typecheck、test、build 命令，不臆造项目命令。
   - 保留现有 CI；必要时增加一个固定 job 名 `verify` 作为聚合门禁。
   - `verify` 必须在每个 PR 上产生明确 success/failure，不能被 workflow-level `paths`、branch filter 或 commit-message filter 跳过。
   - 新增 Action 固定到完整 commit SHA；`GITHUB_TOKEN` 默认只读，job 只声明必要权限。

## GitHub repository settings

先通过一个 setup PR 把上述文件安全合入默认分支并成功运行检查，再设置服务器规则，避免 required check 永久 Pending。

- 开启 merge commit、squash merge、rebase merge 三种方式。
- 开启合并后自动删除 head branch；auto-merge 可开启，但不代替 ruleset。
- Actions 默认 `GITHUB_TOKEN` 为只读，禁止 workflow approve PR。
- 创建或更新一个仅针对默认分支的 active ruleset：
  - 所有更新必须通过 PR。
  - required approvals 为 `0`；不要求 CODEOWNERS review。
  - 必须解决所有 review conversations。
  - 阻止删除与 force push。
  - 不要求 linear history，不要求分支与默认分支保持最新。
  - required status checks 为实际成功运行后读取到的 `verify` 与 `lane-consistency` context；不要猜测 context 名。
  - 默认不配置 bypass actor。紧急情况由管理员临时修改 ruleset，并在后续 PR/issue 留记录。

## 执行与验收

1. 在新分支完成文件变更，运行相关本地测试，不直接 push 默认分支。
2. 创建 setup PR；确认 `verify` 和 `lane-consistency` 都真实出现并通过。
3. 合并 setup PR 后再创建/更新 ruleset 与 repository settings。
4. 用 GitHub API 重新读取最终设置，确认三种 merge 方式、Actions 权限和 ruleset 均符合上述要求。
5. 不创建五个测试 PR；用 lane policy 的自动化测试验证分类边界。
6. 最终报告：修改的文件、真实 required check context、ruleset ID/URL、没有应用的仓库专属规则，以及任何无法完成的权限或计划限制。

若发现现有保护比本基线更严格，不要自动削弱；列出差异并交给用户决定。
