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

完整 SHA 用于锁定版本，构建通过只覆盖实际执行的路径。审查 Dependabot 更新时，仍需评估上游代码的可信度和主版本升级对其他使用场景的影响。

### 人工接管

- 追加提交后，自动合并可能先于重新验证完成。人工编辑 PR 前先关闭该 PR 的自动合并。
- 停用或改造自动合并时，清查并关闭既有请求。
- 启用或恢复前，核验实际主分支保护及适用、继承的 Actions 事件与 actor 策略。平台限制见 [GitHub Actions 调查](external/github-actions.md)。
- 确需 `pull_request_target` 时，仅为必要工作流配置明确许可，只执行可信默认分支代码。

## 发布与回退

- 若合并由 `GITHUB_TOKEN` 引发，需要发布时在 Actions 中手动运行 **Blog build and publish**，选择 `main`；手动触发仍遵循发布条件。原因见[平台事件限制](external/github-actions.md)。
- 工作流只在部署开始前核对产物对应的提交。部署期间若 `main` 有新提交，部署结束后核对线上版本。
- 发布失败后先看 Actions 日志，按需手动回退。回退优先在 `main` 上 revert 出问题的提交，再按新提交构建发布；reset 后强推会改写公开历史，需维护者明确选择。
