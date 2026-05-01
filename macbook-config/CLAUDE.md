# MacBook / Claude Config CLAUDE.md 模板

## 适用范围
适用于 Claude Code 设置、settings.json、hooks、keybindings、statusline、插件配置、本机开发环境与工具化配置任务。

## 目标
优先保证：
- 配置边界清晰
- 风险可控
- 改动可回滚
- 用户知道改动作用域与影响范围

## 默认工作流
1. 先确认本次改动属于：用户级、项目级、还是系统级配置
2. 先确认变更对象：settings、hooks、permissions、env、plugins、keybindings、statusline、shell 配置
3. 先说明影响范围，再修改
4. 修改后给出验证方式与回退路径
5. 涉及共享行为时，先提醒再继续

## 实现原则
- 默认优先最小作用域
- 用户级偏好不要误写到项目级
- 项目级共享规则不要误写到全局用户级
- 不在配置文件中存放明文 secret
- 自动化行为优先说明触发条件、执行时机、失败影响
- 修改 hooks / permissions / env 时，明确安全影响

## 验证要求
默认至少说明：
- 改动文件与作用域
- 如何验证设置已生效
- 是否需要重启 Claude Code / 终端 / 应用
- 如配置出错，如何回滚

## 风险点
- 修改权限、hooks、MCP、token、环境变量前先提醒
- 修改会影响多个项目的共享配置前先提醒
- 涉及第三方 plugin / marketplace 时先说明来源与可信度
- 可能覆盖用户本机现有配置时先确认

## 推荐 skill（最多 5 个）
- `update-config`
- `keybindings-help`
- `statusline`
- `documentation-and-adrs`
- `team-onboarding`

## 使用边界
- 改 `settings.json`、permissions、env、hooks，优先 `update-config`
- 改快捷键，优先 `keybindings-help`
- 改状态栏，优先 `statusline`
- 需要沉淀规范说明，优先 `documentation-and-adrs`
- 需要给团队复用配置说明，优先 `team-onboarding`
