# design-source-to-compose-workflow-guard 使用指南

Version: `2026-05-13-fixed-user-level-install`

这份指南用于说明：

```text
1. 用户级 skill 应该如何安装。
2. 项目级 AGENTS.md / CLAUDE.md 应该放什么。
3. 已经配置事实源后，如何用短 prompt 调用 skill。
4. 不同开发阶段如何使用这个 skill。
```

---

## 1. 先分清三层东西

```text
用户级 skill：长期复用的方法论，不写死项目路径。
项目级 AGENTS.md / CLAUDE.md：当前项目的事实源和长期规则。
单次 prompt：这一次到底要做什么。
```

也就是说：

```text
不要把具体项目路径写进用户级 skill。
不要把每次任务目标长期写死进 AGENTS.md / CLAUDE.md。
不要每次 prompt 都重复一大堆事实源路径。
```

推荐模式：

```text
项目级文件告诉 AI：该看哪些文件、哪些文件只读、哪些规则长期有效。
本轮 prompt 告诉 AI：这次只分析、只实现 token、只做静态 UI、还是只审查。
skill 告诉 AI：不能跳流程、不能混 UI 和业务、怎么拆下一步 prompt。
```

---

## 2. 如何配置用户级 skill

### 2.1 Codex

#### 默认推荐：用户级安装

macOS / Linux：

```bash
mkdir -p "$HOME/.agents/skills/design-source-to-compose-workflow-guard"
cp codex/design-source-to-compose-workflow-guard/SKILL.md "$HOME/.agents/skills/design-source-to-compose-workflow-guard/SKILL.md"
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.agents\skills\design-source-to-compose-workflow-guard"
Copy-Item "codex\design-source-to-compose-workflow-guard\SKILL.md" "$env:USERPROFILE\.agents\skills\design-source-to-compose-workflow-guard\SKILL.md" -Force
```

使用方式：

```text
使用 design-source-to-compose-workflow-guard。
```

或在支持技能选择的环境里直接选择 / 提及该 skill。

#### 可选：项目级安装

只有当这个 skill 是当前仓库专用时，才放到项目里：

```text
<repo>/.agents/skills/design-source-to-compose-workflow-guard/SKILL.md
```

不要把用户级通用 skill 默认放到：

```text
docs/skills/design-source-to-compose-workflow-guard/SKILL.md
```

`docs/skills` 可以放普通说明文档，但不应该作为用户级 skill 的默认安装位置。

### 2.2 Claude Code

#### 默认推荐：用户级安装

macOS / Linux：

```bash
mkdir -p "$HOME/.claude/skills/design-source-to-compose-workflow-guard"
cp claude-code/design-source-to-compose-workflow-guard/SKILL.md "$HOME/.claude/skills/design-source-to-compose-workflow-guard/SKILL.md"
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\design-source-to-compose-workflow-guard"
Copy-Item "claude-code\design-source-to-compose-workflow-guard\SKILL.md" "$env:USERPROFILE\.claude\skills\design-source-to-compose-workflow-guard\SKILL.md" -Force
```

使用方式：

```text
/design-source-to-compose-workflow-guard
```

或：

```text
使用 design-source-to-compose-workflow-guard。
```

#### 可选：项目级安装

只有当这个 skill 是当前仓库专用时，才放到项目里：

```text
<repo>/.claude/skills/design-source-to-compose-workflow-guard/SKILL.md
```

---

## 3. AGENTS.md 应该放什么

`AGENTS.md` 是项目级事实源，更适合给 Codex / 工程执行型 AI 使用。

它应该写长期稳定的事实，不写“今天下一步”。

建议结构：

```text
1. 项目基本信息
2. 当前稳定事实源路径
3. 冻结 UI 源和只读规则
4. 已废弃文件 / 方案
5. 技术栈和目录约定
6. UI 实现流程闸门
7. 禁止事项
8. 验收标准
9. 可用 skills
10. 推荐短 prompt
```

可直接复制：

```text
templates/AGENTS.template.md
```

### AGENTS.md 模板摘要

```markdown
# AGENTS.md

## 项目基本信息

项目名称：
项目类型：Android / Jetpack Compose App
当前阶段：
核心目标：

## 当前稳定事实源

| 类型 | 路径 | 状态 | 说明 |
|---|---|---|---|
| 产品文档 | `填写路径` | 生效 | 需求与产品边界 |
| 冻结 UI 源 | `填写路径` | 生效 / 只读 | 不允许修改 |
| 冻结 CSS | `填写路径` | 生效 / 只读 | 不允许修改 |
| UI Spec | `填写路径` | 生效 / 只读 | UI 规则与组件说明 |
| 架构文档 | `填写路径` | 生效 | Android / Compose 架构约束 |

## UI 实现工作流闸门

1. 先分析冻结 UI 源。
2. 再拆 Design Tokens。
3. 再拆 App 结构能力。
4. 再实现基础组件。
5. 再用 mock state 组装静态 UI。
6. 静态 UI 通过人工截图 / 运行验收后，才允许接真实业务。
```

---

## 4. CLAUDE.md 应该放什么

`CLAUDE.md` 是 Claude Code 的项目级事实源。

它应与 `AGENTS.md` 保持一致，但可以更强调：

```text
- 审查 / 拆解 / 执行边界
- 事实源优先级
- 只审查时不改文件
- 实现时只做本轮允许范围
```

可直接复制：

```text
templates/CLAUDE.template.md
```

### CLAUDE.md 模板摘要

```markdown
# CLAUDE.md

## 事实源优先级

1. 用户当前消息
2. 本 CLAUDE.md
3. AGENTS.md
4. 冻结 UI 源 / UI Spec / 产品文档
5. 架构文档
6. 当前代码

## Claude Code 执行边界

当任务是审查 / 规划：
- 不改文件。
- 不写代码。
- 只输出风险、拆分、下一步 prompt。

当任务是实现：
- 只做本轮明确允许的范围。
- 不顺手重构。
- 不跨阶段接业务逻辑。
```

---

## 5. 最短调用模板

当项目级 `AGENTS.md / CLAUDE.md` 已经写好事实源路径后，每次调用只需要三件事：

```text
1. 使用哪个 skill。
2. 当前目标是什么。
3. 是否允许改代码，以及 next prompt 目标平台是什么。
```

### 通用最短模板

```text
使用 design-source-to-compose-workflow-guard。

当前目标：【写清本轮目标】，不改代码 / 允许修改【范围】。

最后生成下一步 prompt。
next prompt 目标平台：【Codex / Claude Code / generic】。
```

---

## 6. 使用场景示例

### 场景 1：刚冻结 UI，先分析，不改代码

```text
使用 design-source-to-compose-workflow-guard。

当前目标：基于项目 AGENTS.md / CLAUDE.md 中声明的冻结 UI 源，只分析首页进入 Compose 实现前需要拆出的 tokens、App 结构能力、基础组件和页面组件。

不改代码。
最后生成下一步 prompt。
next prompt 目标平台：Codex。
```

### 场景 2：判断现在能不能让 AI 开始实现

```text
使用 design-source-to-compose-workflow-guard。

当前目标：判断当前是否适合进入首页静态 UI 实现阶段。
重点检查是否还缺 design tokens、App 结构能力、基础组件或视觉验收标准。

只审查，不改代码。
最后生成下一步 prompt。
next prompt 目标平台：generic。
```

### 场景 3：只生成 tokens 实现 prompt

```text
使用 design-source-to-compose-workflow-guard。

当前目标：只为 Design Tokens / Theme 生成下一步实现 prompt。
不要涉及页面实现，不要接业务逻辑。

next prompt 目标平台：Codex。
```

### 场景 4：只生成 App 结构能力实现 prompt

```text
使用 design-source-to-compose-workflow-guard。

当前目标：只生成 App 结构能力的下一步 prompt，包括页面背景、统一边距、安全区、状态栏、底部导航留白、通用页面容器。

禁止完整页面实现。
禁止接 ViewModel / Repository / 导航。
next prompt 目标平台：Codex。
```

### 场景 5：只实现基础组件

```text
使用 design-source-to-compose-workflow-guard。

当前目标：生成基础组件实现 prompt，只覆盖卡片、按钮、输入框、icon 容器、section title。

不组装完整页面。
不接真实业务。
next prompt 目标平台：Codex。
```

### 场景 6：只做某个页面静态 UI

```text
使用 design-source-to-compose-workflow-guard。

当前目标：生成首页静态 UI 还原 prompt。
只允许使用 mock state / preview state。
不接真实数据，不接 ViewModel，不改真实导航。

next prompt 目标平台：Codex。
```

### 场景 7：检查 AI 已实现的 UI 是否跑偏

```text
使用 design-source-to-compose-workflow-guard。

当前目标：审查当前首页 Compose 实现是否偏离冻结 UI 源。
重点看颜色、字号、间距、圆角、背景、卡片层级、默认 Material 痕迹、是否混入业务逻辑。

只审查，不改文件。
最后生成修正用的下一步 prompt。
next prompt 目标平台：Claude Code。
```

### 场景 8：静态 UI 通过后，准备接业务

```text
使用 design-source-to-compose-workflow-guard。

当前目标：静态 UI 已人工验收通过。请生成只接入现有业务逻辑的下一步 prompt。
要求保持已验收 UI 结构不变。

next prompt 目标平台：Codex。
```

### 场景 9：用户发现 AI 又想一口气做完

```text
使用 design-source-to-compose-workflow-guard。

当前目标：审查下面这个任务是否过大，并拆成更小的安全步骤。
任务内容：【粘贴原 prompt】

只拆分，不改代码。
最后输出更小的下一步 prompt。
next prompt 目标平台：generic。
```

### 场景 10：已有页面，但想补一个新状态

```text
使用 design-source-to-compose-workflow-guard。

当前目标：只为【状态名称】生成静态 UI prompt。
要求复用已有 tokens、App 结构和基础组件。
不改已验收主页面结构，不接业务逻辑。

next prompt 目标平台：Codex。
```

### 场景 11：BottomSheet / Dialog 单独设计实现

```text
使用 design-source-to-compose-workflow-guard。

当前目标：只分析【BottomSheet / Dialog】静态 UI 的组件结构和实现顺序。
不影响主页面，不接业务逻辑。

最后生成下一步 prompt。
next prompt 目标平台：Codex。
```

### 场景 12：检查组件是否过度抽象

```text
使用 design-source-to-compose-workflow-guard。

当前目标：审查当前 UI 组件拆分是否过度抽象或抽象不足。
重点判断哪些应该是 design-system 基础组件，哪些应该留在页面内部。

只审查，不改代码。
next prompt 目标平台：Claude Code。
```

### 场景 13：冻结 UI 源变更后重新规划

```text
使用 design-source-to-compose-workflow-guard。

当前目标：冻结 UI 源已更新。请重新分析变更影响，只输出 tokens、组件、页面结构、已有代码影响范围。
不改代码。

最后生成下一步 prompt。
next prompt 目标平台：generic。
```

### 场景 14：要让 AI 修 UI 但不动业务

```text
使用 design-source-to-compose-workflow-guard。

当前目标：生成 UI 修正 prompt，只允许调整静态视觉结构和样式。
禁止修改 ViewModel、Repository、数据库、导航和业务逻辑。

next prompt 目标平台：Codex。
```

### 场景 15：阶段完成后复盘

```text
使用 design-source-to-compose-workflow-guard。

当前目标：复盘本阶段是否遵守了冻结 UI → tokens → 组件 → 静态 UI → UI 验收 → 业务接入的流程。
只输出风险、遗留问题和下一阶段建议。
不改代码。

next prompt 目标平台：generic。
```

---

## 7. 什么时候必须停下来

遇到这些情况，skill 应该先拦住，而不是继续生成实现 prompt：

```text
- UI 源还没有冻结。
- 任务要求 UI + 业务 + 数据 + 导航一起实现。
- 还没做静态 UI 验收，就想接真实业务。
- 没有视觉源，却要求产品级 UI 气质。
- 当前任务会引发大范围重构，但没有明确目标。
- 用户只想修 UI，但 prompt 里混入了 ViewModel / Repository / 数据库改动。
```

---

## 8. 最终心法

```text
AGENTS / CLAUDE 管事实源。
prompt 管本轮目标。
skill 管流程边界。

静态 UI 没验收前，不接真实业务。
UI、业务、数据、导航不要混在一个任务里。
```
