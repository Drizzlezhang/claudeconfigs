# CLI Project CLAUDE.md 模板

## 适用范围
适用于命令行工具、开发者工具、本地自动化 CLI、终端交互型程序任务。

## 目标
优先保证：
- 参数接口清晰
- 输出格式稳定
- 错误码与失败语义可预测
- 破坏性命令行为可控

## 默认工作流
1. 先确认命令入口、参数、输出与副作用
2. 先找现有命令模式与 help 文案风格
3. 明确普通路径、错误路径和破坏性路径
4. 实现后验证帮助信息、输出和退出行为
5. 完成后说明回归点与使用示例

## 实现原则
- 参数命名与输出格式优先保持一致
- 不为一次性命令引入过重框架
- 破坏性命令默认保守
- 明确标准输出、错误输出与退出码语义
- 帮助信息应与真实行为一致

## 验证要求
默认至少说明：
- 运行命令与输入样例
- 预期输出或退出结果
- 是否需要测试 / lint / build
- 是否存在破坏性操作风险

## 风险点
- 修改会删改数据、文件、分支、配置时先提醒
- 修改默认参数、输出格式、help 文案时先说明兼容影响
- 涉及 shell 执行或外部命令拼接时优先注意注入风险

## 推荐 skill（最多 5 个）
- `api-and-interface-design`
- `verify-change`
- `code-review`
- `documentation-and-adrs`
- `context-engineering`

## 使用边界
- 参数与命令接口设计优先 `api-and-interface-design`
- 交付前统一 `verify-change`
- 大块改动完成后用 `code-review`
- 需要沉淀命令约定时用 `documentation-and-adrs`
- CLI 带 agent 化上下文时再用 `context-engineering`
