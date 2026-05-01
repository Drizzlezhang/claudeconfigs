# Mobile CLAUDE.md 模板

## 适用范围
适用于移动端功能开发、React Native 页面 / 组件 / 状态逻辑、性能问题、升级迁移任务。

## 目标
优先保证：
- 端上交互正确
- 性能与状态更新可接受
- 改动符合现有移动端架构
- 验证路径明确

## 默认工作流
1. 先确认是页面层、组件层、导航层、原生桥接层、构建层问题
2. 先找现有 RN / 移动端模式
3. 明确平台差异：iOS / Android 是否一致
4. 实现后补运行、构建、关键路径验证方式
5. 若涉及升级或迁移，先说明影响面再执行

## 实现原则
- 优先复用现有导航、状态管理、样式体系
- 不引入超前抽象
- 明确首屏、滚动、列表、动画、网络请求的性能影响
- 需要平台分支时，写清分支边界
- 改动升级项时，优先小步推进并说明回滚点

## 验证要求
默认至少说明：
- 影响平台
- 运行 / 构建 / typecheck 方式
- 手动验证路径
- 是否涉及真机或模拟器验证
- 是否存在升级 / 兼容性风险

## 风险点
- 改动导航、全局状态、启动链路前先提醒
- 改动 RN 升级、原生依赖、桥接层前先提醒
- 改动设计系统、主题、手势、动画库前先说明回归面

## 推荐 skill（最多 5 个）
- `react-native-best-practices`
- `upgrading-react-native`
- `react-native-brownfield-migration`
- `material-3`
- `verify-change`

## 使用边界
- 常规 RN 开发优先 `react-native-best-practices`
- 升级问题优先 `upgrading-react-native`
- 混合接入 / 渐进迁移优先 `react-native-brownfield-migration`
- 偏设计体系落地时优先 `material-3`
- 交付前统一 `verify-change`
