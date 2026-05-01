# claudeconfigs

这个目录用于沉淀一套可复用的 Claude Code 配置模板：
- 1 份全局通用 `CLAUDE.md`
- 若干任务类型目录，每类 1 份专属 `CLAUDE.md`
- 每类附带建议 skill 组合（写在各目录文件内）

## 设计原则
- 全局层只放跨任务稳定规则
- 任务类型层只补充该领域专属约束
- 优先少量高信号 skill，避免重叠
- 先用 `CLAUDE.md`，再考虑 rules / settings / hooks / MCP / plugins

## 目录说明
- `CLAUDE.md`：全局通用模板
- `web-frontend/`：前端 / Web UI 任务
- `interaction-prototyping/`：交互、原型、设计表达任务
- `backend/`：后端接口、服务、数据流任务
- `mobile/`：移动端 / React Native 任务
- `electron/`：Electron 桌面应用任务
- `agent-building/`：Agent、Claude API、MCP、Skill 构建任务
- `macbook-config/`：Claude Code、本机环境、键位、状态栏、工具化配置任务

## 使用方式
1. 先选当前任务最接近的目录
2. 根 `CLAUDE.md` 作为通用基线
3. 再叠加对应子目录的 `CLAUDE.md`
4. 若要真正自动化启用行为，再补 `.claude/settings.json` / hooks / skills

## 当前推荐的全局 skill（最多 5 个）
- `scope-task`
- `plan-task`
- `execute-plan`
- `verify-change`
- `finish-branch`

## 后续可扩展项
- 为每类目录补 `skills.md`
- 为部分目录补 `.claude/settings.json` 模板
- 为特定子树补 path-specific rules
- 为跨项目复用能力整理 plugin 清单
