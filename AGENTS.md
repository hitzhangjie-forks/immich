# AGENTS.md

本 fork 的 AI 合同： [`.harness/rules/fork-workflow.mdc`](.harness/rules/fork-workflow.mdc)。Cursor 经 `.cursor/rules` 加载。只改 `.harness/rules/`。

- `main` 是 `up/main`（immich-app/immich）的快进镜像，同步后推到 `origin/main`。
- `dev` 是可发布的集成分支，也是本地镜像分支。特性在 `feat/*` 或 `fix/*` 上完成后再合入。
- 上游进入本 fork 的方向是 `main` → `dev`。
- 回馈社区时从 `up/main` 单独摘提交。`CONTRIBUTING.md` 不接受 LLM 生成的 PR，由用户本人提交。
