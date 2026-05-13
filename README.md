# design-source-to-compose-workflow-guard

Version: `2026-05-13-fixed-user-level-install`

这是一个**用户级通用 skill**，用于把“冻结 UI 源”安全推进到 Android / Jetpack Compose 实现。

它的核心作用不是直接写代码，而是防止 AI 把这些事情混在同一步：

```text
UI 还原 + 业务逻辑 + 数据层 + 导航 + 表单状态 + 测试 + 清理
```

正确分工是：

```text
用户级 skill：流程守门、拆分方法、下一步 prompt 生成。
项目级 AGENTS.md / CLAUDE.md：稳定事实源、冻结 UI 路径、只读规则、项目长期约束。
单次 prompt：本轮具体目标、是否允许改代码、next prompt 目标平台。
```

---

## 1. 本包内容

```text
design-source-to-compose-workflow-guard/
├── README.md
├── USAGE_GUIDE.md
├── codex/
│   └── design-source-to-compose-workflow-guard/
│       └── SKILL.md
├── claude-code/
│   └── design-source-to-compose-workflow-guard/
│       └── SKILL.md
└── templates/
    ├── AGENTS.template.md
    └── CLAUDE.template.md
```

两个 `SKILL.md` 的核心规则一致：

```text
不绑定具体 AI 工具。
统一写“生成下一步 prompt”。
只有当你在执行前声明 next prompt 目标平台时，才生成对应平台风格的 prompt。
```

---

## 2. 正确安装位置

### 2.1 Codex：用户级安装，默认推荐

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

Codex 项目级安装只在这个 skill 只服务当前仓库时使用：

```text
<repo>/.agents/skills/design-source-to-compose-workflow-guard/SKILL.md
```

不要把用户级通用 skill 默认放到：

```text
docs/skills/...
```

`docs/skills/...` 只能作为普通项目文档手动引用，不是默认推荐的用户级 skill 安装位置。

### 2.2 Claude Code：用户级安装，默认推荐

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

Claude Code 项目级安装只在这个 skill 只服务当前仓库时使用：

```text
<repo>/.claude/skills/design-source-to-compose-workflow-guard/SKILL.md
```

---

## 3. 项目里应该配置什么

在项目根目录放：

```text
AGENTS.md    # 给 Codex / 工程执行型 AI 的项目级事实源
CLAUDE.md    # 给 Claude Code 的项目级事实源
```

它们应该写：

```text
- 项目名称 / 当前阶段
- 产品文档路径
- 冻结 UI HTML / CSS / UI Spec 路径
- 架构文档路径
- 哪些文件只读
- 哪些旧方案已废弃
- 技术栈与目录约定
- 静态 UI 验收前不得接业务
- 可用 skill 名称
```

可以直接复制：

```text
templates/AGENTS.template.md
templates/CLAUDE.template.md
```

---

## 4. 最短使用方式

如果 AGENTS.md / CLAUDE.md 已经写好了事实源路径，每次调用可以很短：

```text
使用 design-source-to-compose-workflow-guard。

当前目标：只分析首页静态 UI 实现前的组件拆分和实现顺序，不改代码。

最后生成下一步 prompt。
next prompt 目标平台：Codex。
```

或者：

```text
/design-source-to-compose-workflow-guard

当前目标：审查现有首页实现是否偏离冻结 UI 源，只审查，不改代码。
最后生成下一步 prompt。
next prompt 目标平台：Claude Code。
```

---

## 5. 一句话原则

```text
AGENTS / CLAUDE 管事实源，prompt 管本轮目标，skill 管流程边界。
```
