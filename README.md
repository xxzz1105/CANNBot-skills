# CANNBot-skills

本仓是 [cann/cannbot-skills](https://gitcode.com/cann/cannbot-skills) 的子集，只包含 GitHub 分发版
[CANNBot](https://github.com/xxzz1105/CANNBot) 里 4 个算子生成插件声明依赖的 37 个 skill。
它作为子模块挂在主仓的 `vendor/cannbot-skills` 下，由插件安装器自动初始化，一般不需要单独克隆。

- 上游提交：`cannbot-skills@267f44b414b6b8c1b91776d7465ecaa1d46fe624`
- 目录层级与上游一致：`ops/`、`community/ops/`、`infra/`
- 除新增本文件外，没有修改任何上游文件；许可证见 [LICENSE](LICENSE)

需要哪些 skill 由上游插件的声明决定（frontmatter 的 `skills:` 和 `plugin-sources.json`），
主仓的 `tools/skill-closure.py` 每次同步时重新推导。上游开发、Issue 和 PR 仍在 GitCode。
