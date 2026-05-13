# CLAUDE.md 模板：项目级 Claude Code 工作上下文

> 这个文件用于给 Claude Code 提供稳定项目事实源。  
> 它应与 AGENTS.md 保持一致，但可以额外强调 Claude Code 的审查、拆解、执行边界。

## 1. 项目基本信息

```text
项目名称：
项目类型：Android / Jetpack Compose App
当前阶段：
核心目标：
```

## 2. 事实源优先级

```text
1. 用户当前消息
2. 本 CLAUDE.md
3. AGENTS.md
4. 冻结 UI 源 / UI Spec / 产品文档
5. 架构文档
6. 当前代码
```

如果事实源冲突：

```text
- 不要猜。
- 先报告冲突。
- 当前用户消息优先。
- 冻结 UI 源优先于 Compose 猜测。
```

## 3. 当前稳定事实源

| 类型 | 路径 | 状态 | 说明 |
|---|---|---|---|
| 产品文档 | `填写路径` | 生效 | 需求与产品边界 |
| 冻结 UI 源 | `填写路径` | 生效 / 只读 | 不允许修改 |
| 冻结 CSS | `填写路径` | 生效 / 只读 | 不允许修改 |
| UI Spec | `填写路径` | 生效 / 只读 | UI 规则与组件说明 |
| 架构文档 | `填写路径` | 生效 | Android / Compose 架构约束 |
| UI 实现指导 | `填写路径` | 生效 | Compose 实现策略 |

## 4. 冻结 UI 源规则

```text
- 冻结 HTML / CSS / UI Spec 是实现依据，不是要修改的文件。
- 不允许自行新增视觉方向。
- 不允许用默认 Material 风格替代设计稿。
- 如果视觉源缺信息，先标注缺口，不要自由发挥。
```

## 5. Claude Code 执行边界

当任务是审查 / 规划：

```text
- 不改文件。
- 不写代码。
- 只输出风险、拆分、下一步 prompt。
```

当任务是实现：

```text
- 只做本轮明确允许的范围。
- 不顺手重构。
- 不跨阶段接业务逻辑。
- 完成后报告修改文件、做了什么、没做什么、如何验收。
```

## 6. UI 实现工作流闸门

```text
冻结 UI 源
↓
拆 tokens
↓
拆 App 结构能力
↓
拆基础组件
↓
mock state 静态 UI
↓
人工 UI 验收
↓
接真实业务
↓
功能验收
```

静态 UI 未验收前，禁止接入：

```text
- ViewModel
- Repository
- 数据库
- 网络
- 真实导航
- 跨页面流程
```

## 7. 禁止事项

```text
- 不修改冻结视觉源。
- 不新增视觉源。
- 不默认套 Material 模板。
- 不把 UI、业务、数据、导航混成一个任务。
- 不把临时实现升级为正式基线。
- 不过度抽象组件。
```

## 8. 可用 skills

```text
- design-source-to-compose-workflow-guard：冻结 UI 源进入 Compose 实现前的流程守门、组件拆解、下一步 prompt 生成。
```

## 9. 使用 skill 时的推荐短 prompt

```text
使用 design-source-to-compose-workflow-guard。

当前目标：审查【页面 / 状态】是否适合进入下一步实现，只审查，不改代码。

最后生成下一步 prompt。
next prompt 目标平台：【Codex / Claude Code / generic】。
```
