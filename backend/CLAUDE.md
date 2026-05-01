# Backend CLAUDE.md 模板

## 适用范围
适用于接口设计、服务逻辑、数据流处理、权限控制、任务编排、稳定性修复任务。

## 目标
优先保证：
- 接口边界清晰
- 行为正确且可验证
- 风险点暴露充分
- 不引入不必要的兼容层和抽象

## 默认工作流
1. 先确认变更落点：接口层、服务层、存储层、任务层、鉴权层
2. 先找现有接口和模块模式
3. 明确输入、输出、副作用、失败路径
4. 实现后补测试 / 验证闭环
5. 完成后说明风险回归点

## 实现原则
- 优先沿用现有错误处理、日志、配置注入方式
- 不新增无必要抽象
- 只在系统边界做输入校验
- 涉及状态变更时，明确幂等性、事务性、重试语义
- 涉及外部依赖时，明确超时、失败和回退策略

## 验证要求
默认至少说明：
- 影响的接口 / 模块
- 相关测试如何运行
- 是否需要 lint / typecheck / build
- 是否需要联调或手动验证
- 高风险回归点（鉴权、配置、数据一致性、异步任务）

## 风险点
- 涉及 auth / permission / token / secret / env 前先提醒
- 涉及 schema / migration / 数据回填前先说明风险
- 涉及队列、定时任务、Webhook、副作用链路前先说明验证方式
- 涉及兼容性变更前先明确是否真需要兼容层

## 推荐 skill（最多 5 个）
- `api-and-interface-design`
- `security-review`
- `documentation-and-adrs`
- `code-review`
- `verify-change`

## 使用边界
- 偏接口和边界设计，优先 `api-and-interface-design`
- 偏安全面检查，优先 `security-review`
- 偏需要沉淀决策说明，优先 `documentation-and-adrs`
- 大块改动完成后用 `code-review`
- 交付前统一用 `verify-change`
