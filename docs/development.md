# 开发与维护

## 安装与预览

```bash
git clone git@github.com:imagebuilder1837/imagebuilder1837.github.io.git
cd imagebuilder1837.github.io
git submodule update --init
npm ci
npm test
npm run server
```

## 验证

`npm test` 只验证站点的基本正确性。本地优先使用现有运行时，检查构建日志中的错误与告警，并按改动范围预览受影响的页面。

## 依赖维护

- 调整或移除 YAML 安全覆盖前，核对上游发布版、锁文件和实际解析结果均避开相关公告，并完成构建与安全审计。覆盖范围保持在受影响的依赖路径；原因见[依赖调查](external/dependencies.md)。
- 处理 MathJax 的间接依赖告警时，先审查 `npm audit fix --force` 的降级建议，按[实际渲染路径](external/dependencies.md#mathjax-的间接依赖)评估风险。

## 依赖自动合并

`main` 的规则集要求通过 PR 和 GitHub Actions 的 `build` 检查。管理员享有直接推送豁免，自动合并仍受规则约束。其他变更合入 `main` 后，PR 可沿用先前的检查结果，因此分别通过验证的更新组合起来仍可能出现兼容性问题。

自动合并信任 Dependabot 提交的更新，包括主版本升级。Actions 使用主版本标签，上游移动标签后，同一提交再次构建时也可能使用新版 Action。PR 构建只验证实际执行的路径，部署步骤的兼容性要到发布时才能确认。

需要人工修改时，先关闭原 Dependabot PR，另开人工 PR。直接向机器人 PR 追加提交后，构建通过仍可能触发自动合并。

## 发布与回退

- 若合并由 `GITHUB_TOKEN` 引发，需要发布时在 Actions 中手动运行 **Blog build and publish**，选择 `main`；手动触发仍遵循发布条件。原因见[平台事件限制](external/github-actions.md)。
- 工作流只在部署开始前核对产物对应的提交。部署期间若 `main` 有新提交，部署结束后核对线上版本。
- 发布失败后先看 Actions 日志，按需手动回退。回退优先在 `main` 上 revert 出问题的提交，再按新提交构建发布；reset 后强推会改写公开历史，需维护者明确选择。
