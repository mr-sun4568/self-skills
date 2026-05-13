---
name: design-source-to-compose-workflow-guard
description: Use this skill when a frozen UI design source such as HTML/CSS, UI spec, screenshot, Figma export, or design doc is about to be converted into Android Jetpack Compose implementation. It is a user-level, project-agnostic workflow guard: analyze sources, split tokens/components/app structure/page states, separate static UI from business logic, and generate the next prompt when requested.
---

# design-source-to-compose-workflow-guard

Version: `2026-05-13-fixed-user-level-install`

## 0. Skill positioning

This is a **user-level, project-agnostic workflow guard**.

It should not contain hardcoded project paths such as a specific app name, a specific `ui-visual-source/...` file, or a specific Android module path.

Use it across projects when the user has a frozen design source and wants to move toward Android / Jetpack Compose implementation without letting AI mix visual restoration, business logic, data, navigation, and testing in one step.

The correct division is:

```text
User-level skill: reusable workflow method and guardrails.
Project-level AGENTS.md / CLAUDE.md: stable project facts, source paths, read-only files, long-term rules.
Single-turn prompt: current task goal, allowed actions, whether to edit files, next prompt target platform.
```

## 1. Purpose

Prevent this common AI-assisted App development failure mode:

```text
Frozen UI source + project docs
↓
AI directly implements UI + business + data + navigation together
↓
The code compiles, but visual quality and product feeling are wrong
```

Use this workflow instead:

```text
Frozen design source
↓
Analyze UI structure
↓
Extract design tokens
↓
Extract app-level structure capabilities
↓
Extract reusable base components
↓
Extract page / state-specific components
↓
Assemble static UI with mock state
↓
Human screenshot / running UI review
↓
Connect ViewModel / Repository / navigation / real business logic
↓
Functional review
↓
Testing and bug fixes
```

## 2. When to use

Use this skill when:

- The user has a frozen UI source, UI spec, screenshot, Figma export, HTML/CSS, or design doc.
- The user wants Android / Jetpack Compose implementation planning or next-step prompt generation.
- The page is visually sensitive, consumer-facing, or frequently opened.
- The task may accidentally combine UI, business logic, data layer, navigation, form state, tests, and cleanup.
- The user asks whether the next implementation step is safe.
- The user asks for a next prompt after design-source analysis.

Do **not** use this skill for:

- Pure backend work.
- Generic code cleanup unrelated to frozen UI implementation.
- Generating a brand-new visual direction from scratch.
- Replacing design work with Compose guesswork.

## 3. Source reading priority

When running the skill, use this priority:

```text
1. Current user prompt: current task, explicit overrides, whether edits are allowed, next prompt target platform.
2. Project-level AGENTS.md / CLAUDE.md: stable facts, frozen UI source paths, read-only rules, project rules.
3. Frozen design sources: HTML / CSS / UI spec / screenshots / Figma export / flow map.
4. Architecture / implementation docs.
5. Current code.
```

If AGENTS.md / CLAUDE.md already declares the frozen UI source paths, do **not** require the user to repeat those paths in every prompt.

If a critical source path is missing, ask for the smallest missing item, or produce a safe analysis with an explicit "missing source" section.

If sources conflict:

```text
- Current user prompt overrides previous assumptions.
- Frozen UI source wins over Compose guesswork.
- UI spec wins over default Material behavior.
- Report conflicts instead of silently redesigning.
```

## 4. Core rules

### 4.1 Do not jump from design source to full feature implementation

Never recommend one broad task like:

```text
Implement this page.
Implement this stage.
Implement the full feature.
Implement UI + logic + navigation.
```

Split into:

```text
1. Analysis only, no code changes
2. Design token verification / extraction
3. App structure capabilities
4. Base components
5. Page / state-specific static UI with mock state
6. Human UI review
7. Business logic connection
8. Functional review / tests / cleanup
```

### 4.2 Static UI and business logic must be separated

For visually sensitive pages:

```text
Static UI review must happen before business logic connection.
```

Before UI review passes, do not recommend connecting:

```text
- ViewModel
- Repository
- database
- network
- real navigation
- persistence
- cross-page business flow
```

### 4.3 Preserve frozen design sources

Frozen design sources are references, not files to edit.

Do not modify:

```text
- frozen HTML
- frozen CSS
- frozen UI spec
- frozen screenshots / design exports
- frozen flow maps
```

If the design source is incomplete, report the gap. Do not invent a new visual direction.

### 4.4 Do not let AI redesign in Compose

Disallow:

```text
- Default Material style replacing the frozen source
- Free-form redesign
- Random new colors, shadows, spacing, or components
- New visual source files without user approval
- “Good enough” template UI when the design source already exists
```

### 4.5 Component abstraction must be controlled

Avoid both extremes:

```text
- No abstraction: repeated UI code everywhere
- Over-abstraction: meaningless BaseXXX / CommonXXX / GenericXXX wrappers
```

Recommended rule:

```text
Extract shared components only when they are reused at least twice or are part of the design system / app structure foundation.
Keep one-off decorative structures local until reuse is proven.
```

### 4.6 Every generated next prompt must be narrow

Each next prompt must include:

```text
- Task goal
- Allowed file scope
- Forbidden actions
- Required reference sources
- Output format
- Acceptance criteria
- Whether code changes are allowed
- Whether business logic connection is allowed
- Whether visual source modification is forbidden
```

## 5. Required output when analyzing

Use this structure unless the user asks otherwise:

```markdown
# design-source-to-compose-workflow-guard 执行结果

## 1. 当前阶段判断

## 2. 事实源读取情况

## 3. 是否存在流程风险

## 4. 需要先拆出的 Design Tokens

## 5. 需要先抽出的 App 结构能力

## 6. 基础组件清单

## 7. 页面 / 状态组件清单

## 8. 已有实现如何处理

## 9. 推荐执行顺序

## 10. 本轮不应该做什么

## 11. 下一步 Prompt
```

## 6. Stage judgment checklist

Classify the current task as one of:

```text
- design-source analysis only
- token extraction / verification
- app-structure extraction
- base component implementation
- page static UI implementation
- UI review / deviation check
- business logic connection after UI review
- test / bugfix / cleanup
```

Also state whether it is safe to proceed to implementation.

## 7. Risk checklist

Before generating an implementation prompt, check whether the task mixes:

```text
- UI
- business logic
- data layer
- navigation
- form state
- tests
- cleanup
```

If mixed, split the task first.

## 8. Analysis dimensions

### 8.1 Design tokens

Check or extract:

```text
- colors
- typography
- spacing
- radius
- shadows
- gradients
- background surfaces
- icon containers
- motion / transition timing if applicable
```

### 8.2 App-level structure capabilities

Identify reusable structure capabilities:

```text
- app background
- page scaffold
- safe area handling
- status bar handling
- navigation bar handling
- page padding
- scroll behavior
- bottom dock / bottom navigation spacing
- bottom sheet container
- dialog container
- shared card container
- shared button surface
- shared input field surface
```

### 8.3 Base components

Identify reusable components that should exist before full pages:

```text
- card
- primary button
- secondary button
- text field
- segmented control
- avatar
- icon container
- section title
- dialog shell
- bottom sheet shell
- bottom navigation item
```

### 8.4 Page / state components

List page-only structures separately.

Do not force one-off decorative elements into global components.

### 8.5 Existing implementation handling

If code exists, classify it as:

```text
- reusable and can be preserved
- temporary and should not become baseline
- must be protected because it already works
- can be replaced only after UI review
```

## 9. Next prompt target handling

The skill itself remains platform-neutral.

If the user says:

```text
next prompt target: Codex
next prompt target: Claude Code
next prompt target: generic
```

Then adapt **only the generated next prompt**.

Do not hardcode a specific AI tool name unless the user explicitly provides the target platform.

For an engineering execution platform, the prompt should be stricter about:

```text
- allowed file scope
- no broad refactor
- no browser preview assumptions unless the user explicitly allows it
- compile / test commands only if known
- concise completion report
```

For a review / planning platform, the prompt should be stricter about:

```text
- no code changes
- no file edits
- output review only
- risk checklist
- smaller next execution prompt
```

## 10. Safe next prompt templates

### 10.1 Analysis only

```text
使用 design-source-to-compose-workflow-guard。

当前目标：只分析当前冻结 UI 视觉源和 Android / Compose 工程，不修改任何文件，不写代码。

请优先读取项目 AGENTS.md / CLAUDE.md 中声明的事实源，再读取冻结视觉源、UI spec、架构文档和现有代码。

要求：
1. 判断当前是否适合进入实现阶段。
2. 拆出 design tokens。
3. 拆出 App 结构能力。
4. 拆出基础组件。
5. 拆出页面 / 状态组件。
6. 标记已有可复用实现。
7. 标记临时实现，不允许作为正式 UI 基线。
8. 区分静态 UI 还原和业务逻辑接入。
9. 给出推荐执行顺序。
10. 最后生成下一步 prompt。

禁止：
- 不修改文件。
- 不写代码。
- 不接 ViewModel / Repository / 真实导航。
- 不修改冻结 HTML / CSS / UI spec。
- 不新增视觉源。

next prompt 目标平台：【Codex / Claude Code / generic】。
```

### 10.2 App structure only

```text
使用 design-source-to-compose-workflow-guard。

执行下一步任务：只实现 App 结构能力。

只允许实现页面级通用结构，不实现完整业务页面，不接真实业务数据。

允许范围：
- App 背景
- 页面 scaffold
- safe area / status bar / navigation bar 适配
- 页面统一边距
- 滚动容器
- 底部 dock / bottom nav 留白
- 通用卡片 / 弹窗 / BottomSheet 容器基础结构

禁止：
- 不实现完整页面。
- 不接 ViewModel / Repository / 真实导航。
- 不新增业务功能。
- 不修改冻结 HTML / CSS / UI spec。
- 不新增视觉源。
- 不使用默认 Material 视觉替代设计源。
- 不做大范围重构。

完成后只输出：
1. 修改文件列表。
2. 本次实现的 App 结构能力。
3. 没做哪些业务逻辑。
4. 是否修改冻结文件。
5. 如何运行 / 查看。
6. 后续建议的下一步 prompt。
```

### 10.3 Base components only

```text
使用 design-source-to-compose-workflow-guard。

执行下一步任务：只实现基础 UI 组件。

只实现可复用基础组件，不组装完整页面，不接真实业务数据。

要求：
1. 严格使用已有 Design Tokens / Theme。
2. 组件视觉必须服务冻结 UI 源。
3. 不使用默认 Material Button / TextField / Card 的视觉作为最终效果。
4. 组件命名遵循项目已有命名风格。
5. 只实现本轮明确列出的组件。

禁止：
- 不组装完整页面。
- 不接 ViewModel / Repository / 真实导航。
- 不新增业务功能。
- 不修改冻结 HTML / CSS / UI spec。
- 不新增视觉源。
- 不做大范围重构。

完成后只输出：
1. 修改文件列表。
2. 新增 / 调整的基础组件。
3. 每个组件对应的视觉源依据。
4. 没做哪些页面和业务逻辑。
5. 如何运行 / 查看。
6. 后续建议的下一步 prompt。
```

### 10.4 Static UI only

```text
使用 design-source-to-compose-workflow-guard。

执行下一步任务：只做【页面 / 状态名称】静态 UI 还原。

只使用 mock state / preview state 组装静态 UI。
不接真实数据，不接 Repository，不接 ViewModel，不改真实导航。

严格参考：
- 项目 AGENTS.md / CLAUDE.md 中声明的冻结视觉源
- UI spec
- 已有 Design Tokens / Theme
- 已有 App 结构能力
- 已有基础组件

要求：
1. 颜色、字号、间距、圆角、阴影、背景、卡片、按钮、输入框尽量贴近冻结视觉源。
2. 使用已实现的 App 结构能力和基础组件。
3. 页面结构先服务视觉还原。
4. 完成后用于人工截图 / 运行验收。
5. 当前实现通过 UI 验收前，不进入业务接入。

禁止：
- 不接 ViewModel / Repository / 真实导航。
- 不新增业务功能。
- 不修改冻结 HTML / CSS / UI spec。
- 不新增视觉源。
- 不使用默认 Material 视觉替代设计源。
- 不顺手重构数据层 / 架构层。

完成后只输出：
1. 修改文件列表。
2. 对照视觉源还原了哪些结构。
3. 没接哪些业务逻辑。
4. 是否修改冻结文件。
5. 如何运行 / 查看。
6. UI 验收前不得继续推进的提醒。
7. 后续建议的下一步 prompt。
```

### 10.5 Connect business logic after UI review

```text
使用 design-source-to-compose-workflow-guard。

执行下一步任务：在【页面 / 状态名称】静态 UI 已通过人工验收的前提下，接入现有业务逻辑。

只接入当前页面所需逻辑，不改变已验收视觉结构。

允许：
- 接入 ViewModel state。
- 接入 Repository。
- 接入字段校验。
- 接入保存 / 更新 / 跳转。
- 补充必要测试。

禁止：
- 不重写已验收静态 UI 结构。
- 不改变颜色、字号、间距、圆角、阴影、背景。
- 不新增默认 Material 视觉。
- 不新增阶段外功能。
- 不修改冻结 HTML / CSS / UI spec。
- 不做大范围重构。

完成后只输出：
1. 修改文件列表。
2. 接入了哪些业务逻辑。
3. 视觉是否保持不变。
4. 测试结果。
5. 如何运行 / 查看。
6. 后续建议的下一步 prompt。
```

## 11. Stop conditions

Stop and report risk instead of generating broad implementation instructions when:

```text
- The design source is not frozen.
- The task asks to implement UI + business + data + navigation together.
- The user has not identified which page / state to implement.
- The requested page has no visual source but the user expects product-level UI.
- The previous static UI has not been reviewed but the user wants to connect business logic.
- The next task would require broad refactoring without a clear goal.
```

When stopped, provide a smaller safe next prompt.
