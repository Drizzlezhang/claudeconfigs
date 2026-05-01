# claudeconfigs

这是一个可复用的 Claude Code 配置模板库。

目标：把多类研发任务沉淀成可复制、可裁剪、可继续演进的项目级模板，而不是只保留一份大而全的全局 `CLAUDE.md`。

## 这个仓库是什么
这个仓库存放两层模板：
- 根 `CLAUDE.md`：跨任务稳定生效的全局基线
- 各任务类型目录：可直接复制到真实项目中的项目级模板

每个任务类型目录最终都包含：
- `CLAUDE.md`
- `.claude/settings.json`
- `.claudeignore`
- `.claude/agents/*.md`

## 设计原则
- 全局层只放跨任务稳定规则
- 任务类型层只补充该领域专属约束
- 优先少量高信号 skill，避免重叠
- 先用 `CLAUDE.md`，再考虑 rules / settings / hooks / MCP / plugins
- 能放更小作用域的规则，就不要塞到根 `CLAUDE.md`

## 如何选择模板
按当前任务主属性选最接近目录：
- Web 页面、组件、交互实现 → `web-frontend/`
- 交互方案、原型、设计表达 → `interaction-prototyping/`
- 接口、服务、数据流、权限 → `backend/`
- React Native / 移动端 → `mobile/`
- Electron 桌面应用 → `electron/`
- Claude API / MCP / Agent / Skill → `agent-building/`
- Claude Code / 本机配置 / 键位 / 状态栏 → `macbook-config/`
- CLI 工具 → `cli-project/`
- 脚本、采集、抓取 → `scripts-and-crawlers/`
- 部署辅助、发布前后检查、环境配置 → `deployment-support/`
- 工程阅读、架构梳理、技术调研 → `engineering-reading/`

## 目录说明
- `CLAUDE.md`：全局通用模板
- `shared/`：供维护者复用的基础模板，不是最终用户直接入口
- `web-frontend/`：前端 / Web UI 任务模板
- `interaction-prototyping/`：交互、原型、设计表达任务模板
- `backend/`：后端接口、服务、数据流任务模板
- `mobile/`：移动端 / React Native 模板
- `electron/`：Electron 模板
- `agent-building/`：Agent / MCP / Claude API / Skill 模板
- `macbook-config/`：Claude Code 与本机配置模板
- `cli-project/`：CLI 项目模板
- `scripts-and-crawlers/`：脚本与爬虫项目模板
- `deployment-support/`：辅助部署项目模板
- `engineering-reading/`：工程阅读项目模板

## 每类模板包含什么
每类目录都应包含：
- `CLAUDE.md`：该类任务的专属规则
- `.claude/settings.json`：项目级默认设置模板
- `.claudeignore`：减少上下文污染与敏感文件误读
- `.claude/agents/*.md`：项目级 agent 模板

## 当前推荐的全局 skill（最多 5 个）
- `scope-task`
- `plan-task`
- `execute-plan`
- `verify-change`
- `finish-branch`

## 如何从模板演进到真实项目
建议顺序：
1. 先复制对应目录的 `CLAUDE.md`
2. 再复制 `.claude/settings.json`
3. 按需复制 `.claude/agents/*.md`
4. 最后根据真实项目缩紧权限、ignore 范围与 agent 描述

如果只是个人偏好，不要写进项目模板，优先放到用户级 `~/.claude/CLAUDE.md` 或用户 settings。

## 后续扩展方向
- 为部分目录补 path-specific rules
- 为部分高频目录补 hooks 模板
- 为可复用能力补 plugin 清单
- 为不同技术栈拆更细的子模板
