# AgentCorp OS Design System

> 企业级 AI Ops 控制台设计系统 · 深色高端 SaaS · 老板工作台
> Surface: web (desktop-first dark console)

一套面向「运营整家 AI 公司」的老板工作台设计系统。它刻画的是真实可用的指挥中心：极端纯黑画布（wrap 风格）、纯白高对比文字、克制的青色单强调与状态灯——每个发光元素像在虚空里点亮，信息密度高但层级清晰。

## Product Overview

**Source product — AgentCorp OS** is an operations platform for the boss of an AI company. The boss creates AI Agent employees spanning product, engineering, design, marketing, customer service, data, finance, and legal capabilities; configures each Agent's skills, tools, permissions, memory, and KPIs; and orchestrates reporting relationships in a visual org chart. The boss issues goals through a task command deck, and the platform auto-decomposes tasks, assigns them to Agents, tracks execution, and aggregates results and risks. (面向 AI 公司老板的组织运营平台。)

**Primary surfaces:**
- **Boss workbench (four-zone shell):** left navigation (组织架构 / AI 员工 / 任务指令 / 执行中 / 数据看板 / 知识库 / 权限管理) + top bar (workspace switcher · search · "create AI employee" · boss account) + center canvas (boss and role-based Agent nodes) + right inspector (能力/工具/权限/记忆/当前任务/KPI) + bottom command deck (指令输入 · 分配对象 · 优先级 · 执行时间线).
- **Org-chart canvas:** a boss node plus role Agent nodes connected by reporting lines; each node carries a role-color accent, a status light, and a live task count.
- **Inspector / command deck / execution timeline:** the selected Agent's skills · tools · permissions · memory · KPI; the bottom deck issues goals and replays Agent execution logs in real time.

**Core capabilities:** The platform enables Agent orchestration and reporting-line governance · automatic task decomposition and assignment · execution-progress tracking · KPI rollup · risk early warning · knowledge base and permission governance. It provides a single boss-facing workspace designed for running an entire AI company from one console.

**Source basis:** `context/source-context.md` (no GitHub repositories, no local code folders linked); the brand screenshot `assets/agentcorp-os-dashboard.png` is the sole external evidence — every color token is sampled from it.

## Package Contents / 包内容

```
.
├── DESIGN.md                  # 规范源文件（color/type/spacing/layout/components/motion/voice/anti-patterns）
├── colors_and_type.css        # token 唯一来源（颜色/字体/间距/圆角/阴影/动效/z-index）
├── README.md                  # 本文件
├── SKILL.md                   # Agent 可调用的技能入口（YAML frontmatter）
├── assets/
│   ├── agentcorp-os-dashboard.png   # 原始产品截图（证据，byte-for-byte 保留）
│   ├── logo-mark.svg                # 几何 A 品牌标（重建）
│   └── wordmark.svg                 # AgentCorp OS 字标（重建）
├── build/
│   └── brand-screenshot.png    # 截图字节级副本（运行期/打包保留）
├── preview/                    # 分屏可审阅卡片（见下方 Preview Manifest）
├── source_examples/            # 高信号参考组件实现
│   ├── OrgNode.jsx
│   ├── CommandBar.jsx
│   └── README.md
└── ui_kits/app/                # 应用级界面套件（可运行 React 入口）
    ├── index.html
    ├── README.md
    └── components/
        ├── App.jsx · Sidebar.jsx · AgentList.jsx
        ├── Workspace.jsx · Inspector.jsx
        ├── CommandBar.jsx · AgentCard.jsx
```

> `fonts/` 目录预留但无网络字体文件：系统使用 SF Pro / PingFang SC / JetBrains Mono 系统栈（详见 `colors_and_type.css` 字体段）。

## Preview Manifest

每张卡片 `<link>` 引用 `colors_and_type.css`，在右侧 `Design System` 面板可逐张审阅：

| 路径 | 审阅重点 | 演示的 token / 组件 |
|---|---|---|
| `preview/colors-primary.html` | 主强调青、状态色、Agent 角色调 | `--ac-accent*` · 状态色 + `-soft` · 9 个角色色 |
| `preview/colors-theme-dark.html` | 深色表面分层、文字三档、嵌套 elevation | `--ac-bg*` · `--ac-surface-1..4` · `--ac-fg*` · `--ac-border*` |
| `preview/typography-specimens.html` | 字族、字号尺度、等宽数值 KPI | `--ac-font-*` · `--ac-fs-*` · tabular-nums |
| `preview/spacing-tokens.html` | 4px 基线刻度、布局节奏 | `--ac-sp-*` · `--ac-sidebar-w` 等布局 token |
| `preview/spacing-radius.html` | 克制圆角、徽章 pill | `--ac-radius-*` · 状态徽章 |
| `preview/spacing-shadows.html` | 细腻分层阴影、聚焦辉光 | `--ac-shadow-*` · `--ac-glow-accent` |
| `preview/components-buttons.html` | 按钮类型/尺寸/状态 | Primary/Secondary/Ghost/Danger · sm/默认/lg |
| `preview/components-inputs.html` | 输入/表单/段控/开关 | input · textarea · segmented · switch · error 态 |
| `preview/brand-assets.html` | 品牌标、截图、来源归属 | `assets/*.svg` · `build/brand-screenshot.png` |

## Reuse Workflow

1. **读规范**：先读 `DESIGN.md`（语义与反模式）与 `colors_and_type.css`（token 值）。
2. **绑定 token**：在新产物 `<link>` 引入 `colors_and_type.css`，或在 `:root` 复制 token——**禁止在组件里硬编码 hex**。
3. **取组件**：单组件看 `source_examples/`；整页组合看 `ui_kits/app/`。
4. **守契约**：极端纯黑底（`#000`）、青色单强调（≤2 处/画面）、四区 shell 不破坏、数值等宽、无营销 hero/暖米底/装饰圆球（见 `DESIGN.md` §9）。
5. **审阅**：对照 `preview/` 卡片核对视觉一致性。

## Source References

- 规范源：`DESIGN.md`
- Token 源：`colors_and_type.css`
- 证据：`context/source-context.md`、`assets/agentcorp-os-dashboard.png`、`build/brand-screenshot.png`
- 无 GitHub 仓库 / 本地代码链接；品牌素材截图为本系统唯一外部证据，token 据此采样。

## Provenance

Formalized by Open Design from candidate 6941b3e2-adc4-4a4e-9774-50e00835a271.
