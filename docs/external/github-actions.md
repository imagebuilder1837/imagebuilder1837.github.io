# GitHub Actions 与自动合并

- 由 `GITHUB_TOKEN` 引发的 push 不触发后续 push 工作流。参见[平台事件限制](https://docs.github.com/en/actions/concepts/security/github_token)。
- 仓库自动合并开关与既有 PR 自动合并请求分别管理；停用时还需撤销已开启的请求。
- [Dependabot 配置项](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference)中没有自动合并开关。[GitHub 官方示例](https://docs.github.com/en/code-security/tutorials/secure-your-dependencies/automate-dependabot-with-actions#enabling-automerge-on-a-pull-request)用 `pull_request` 触发工作流，显式为 `GITHUB_TOKEN` 设置 `contents: write` 和 `pull-requests: write`，再用 `gh pr merge --auto` 为符合条件的 PR 开启自动合并。
