# AGENTS.md 模板：项目级 AI 工作上下文

> 这个文件用于给 Codex / 其他工程执行型 AI 提供稳定项目事实源。  
> 它不负责写“今天下一步做什么”，只负责写长期有效的项目约束和事实源路径。

## 1. 项目基本信息

```text
项目名称：
项目类型：Android / Jetpack Compose App
当前阶段：
核心目标：
```

## 2. 当前稳定事实源

| 类型 | 路径 | 状态 | 说明 |
|---|---|---|---|
| 产品文档 | `填写路径` | 生效 | 需求与产品边界 |
| 冻结 UI 源 | `填写路径` | 生效 / 只读 | 不允许修改 |
| 冻结 CSS | `填写路径` | 生效 / 只读 | 不允许修改 |
| UI Spec | `填写路径` | 生效 / 只读 | UI 规则与组件说明 |
| 架构文档 | `填写路径` | 生效 | Android / Compose 架构约束 |
| UI 实现指导 | `填写路径` | 生效 | Compose 实现策略 |

## 3. 冻结 UI 源规则

以下文件是当前实现必须对齐的视觉源：

```text
- path/to/frozen-ui.html
- path/to/frozen-ui.css
- path/to/ui-spec.md
```

规则：

```text
- 冻结 UI 源只读，不允许修改。
- Compose 实现必须服务这些视觉源。
- 不允许用默认 Material 风格替代视觉源。
- 如果视觉源与代码冲突，优先报告冲突，不要自行改设计。
```

## 4. 已废弃 / 禁止继续使用的文件或方案

```text
- path/to/old-file.html：已废弃，不能作为实现依据。
- 某某旧方案：已否定，不能继续沿用。
```

## 5. 当前技术栈与目录约定

```text
Android：
Compose：
Kotlin：
架构模式：
数据层：
主题 / tokens 目录：
基础组件目录：
页面目录：
```

## 6. UI 实现工作流闸门

必须遵守：

```text
1. 先分析冻结 UI 源。
2. 再拆 Design Tokens。
3. 再拆 App 结构能力。
4. 再实现基础组件。
5. 再用 mock state 组装静态 UI。
6. 静态 UI 通过人工截图 / 运行验收后，才允许接真实业务。
```

禁止一口气执行：

```text
UI + ViewModel + Repository + 导航 + 数据库 + 测试
```

## 7. 禁止事项

```text
- 不修改冻结 HTML / CSS / UI Spec。
- 不新增视觉源。
- 不用默认 Material 视觉替代冻结设计。
- 不在静态 UI 验收前接真实业务。
- 不做大范围重构。
- 不把一次性页面装饰强行抽成全局组件。
- 不把临时 mock 实现当成正式架构基线。
```

## 8. 验收标准

静态 UI 验收前，重点检查：

```text
- 页面结构
- 背景
- 颜色
- 字号
- 间距
- 圆角
- 阴影
- 卡片层级
- 按钮 / 输入框 / icon 容器
- 状态切换
- 是否混入默认 Material 风格
```

## 9. 可用 skills

```text
- design-source-to-compose-workflow-guard：冻结 UI 源进入 Compose 实现前的流程守门、组件拆解、下一步 prompt 生成。
```

## 10. 使用 skill 时的推荐短 prompt

```text
使用 design-source-to-compose-workflow-guard。

当前目标：只分析【页面 / 状态】静态 UI 实现前的组件拆分和实现顺序，不改代码。

最后生成下一步 prompt。
next prompt 目标平台：【Codex / Claude Code / generic】。
```
