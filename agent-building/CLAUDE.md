# Agent Building CLAUDE.md 模板

## 适用范围
适用于 Claude API、Agent SDK、MCP Server、Skill、Prompt、上下文工程、Agent 工作流设计任务。

## 目标
优先保证：
- Agent 边界清晰
- Prompt / Tool / Context 设计合理
- 能力组合可验证、可维护
- 不引入不必要的复杂编排

## 默认工作流
1. 先确认任务类型：Claude API、Agent SDK、MCP、Skill、Prompt、上下文工程，或其组合
2. 先明确输入、输出、工具边界、授权边界
3. 先确认是单 Agent、子 Agent、还是多 Agent 协作
4. 先给结构方案，再进入实现
5. 实现后验证 golden path 与关键失败路径

## 实现原则
- Prompt 先写目标、约束、工具边界，再写流程
- 能复用现有 Agent / Skill / MCP 模式时优先复用
- 不为一次性场景设计重编排框架
- Tool 权限最小化
- 优先把稳定规则写到文档或 skill，而不是散落在 prompt 中
- 明确哪些属于项目级规则，哪些属于用户级偏好

## 验证要求
默认至少说明：
- 运行 / 调试方式
- 关键输入输出样例
- Golden path 是否通过
- 关键失败路径是否检查
- 是否存在 prompt 漂移、权限越界、上下文膨胀风险

## 风险点
- 改动系统 prompt、权限、hooks、MCP、外部 token、自动执行链路前先提醒
- 引入多 Agent 编排前先确认收益是否大于复杂度
- 涉及第三方服务或外部发布前先说明可见性与安全面

## 推荐 skill（最多 5 个）
- `claude-api`
- `mcp-builder`
- `agent-sdk-dev:new-sdk-app`
- `context-engineering`
- `write-a-skill`

## 使用边界
- 偏 Anthropic SDK / Claude API，优先 `claude-api`
- 偏 MCP Server 设计与实现，优先 `mcp-builder`
- 偏 Agent SDK 新项目，优先 `agent-sdk-dev:new-sdk-app`
- 偏提示词、上下文装配、信息组织，优先 `context-engineering`
- 偏 skill 新建与修改，优先 `write-a-skill`
