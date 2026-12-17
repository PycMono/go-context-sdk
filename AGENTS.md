# AGENTS.md

本文件是本仓库的 AI 开发规范，适用于所有 AI 编码助手（Claude、Codex、Gemini CLI、Antigravity/agy、OpenCode 等）。修改代码前请先阅读本文件与根目录 `README.md`；本文件写法参考 `go-framework/README.md` 的「AI 规范自动加载说明」。

## 仓库信息

- SDK：`go-context-sdk`
- Go 模块：`github.com/PycMono/go-context-sdk`

## 修改 SDK 后必须同步/提醒 go-framework

只要修改了本 SDK 的代码、配置、错误码、依赖版本、行为语义、示例或文档，完成后**必须主动提醒用户并检查是否需要同步更新** `/Users/allen/projects/work/github/go-framework` 项目：

1. `go.mod` / `go.sum`：升级本 SDK 的依赖版本。
2. `README.md`：SDK 接入场景、能力说明、目录与接口说明。
3. `AGENTS.md`：若规范、错误契约、接入方式发生变化。
4. `.claude/skills/go-framework/SKILL.md`：若开发流程或完成前检查项发生变化。
5. `internal/convention/`：若新增可自动化校验的规范，需补充规范测试。
6. `infrastructure/driver/` 等集成代码：适配新的 SDK API。
7. `config.example.json`：若新增或变更配置字段。

未经用户明确要求在 go-framework 中同步规则或更新文档前，不得声称任务已完整完成。

## 开发约束

- 遵循本仓库 `README.md` 及现有代码风格；导出类型、函数、方法、字段须有中文注释。
- 所有外部依赖/连接调用传入 `context.Context`；禁止无退出机制的长期 goroutine；并发逻辑需通过 `go test -race`。
- 禁止死代码、临时补丁与过度设计；修改范围限定在当前需求及直接关联调用链内。
- 未经用户明确要求，禁止执行 `git commit`、`git push` 或创建/推送 tag。
- 修改后执行验证：`go mod tidy -diff`、`gofmt -l .`、`go build ./...`、`go vet ./...`、`go test ./...`；依赖真实 Redis/MySQL/Mongo 等外部服务无法执行时须如实说明。
