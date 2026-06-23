---
name: agentcorp-os-design-system
description: Enterprise dark-mode SaaS control-console design system for AgentCorp OS — an AI company operations platform for bosses. Use it to generate boss workbench surfaces, org-chart canvases, agent detail inspectors, task command decks, and execution timelines. Ships tokens, components, focused preview cards, and a runnable React UI kit.
user-invocable: true
---

# AgentCorp OS Design System

## What's inside

A reusable Claude Design-style skill package. Read these before generating any artifact:

- `README.md` — package guide with Product Overview, Preview Manifest, and Reuse Workflow.
- `DESIGN.md` — canonical rules document: visual theme, color, typography, spacing, layout, components, motion, voice, and anti-patterns.
- `colors_and_type.css` — the **single source of truth for tokens** (color / typography / spacing / radius / shadow / motion / z-index). Link it; never re-declare hex in components.
- `preview/` — 9 focused, reviewable HTML cards (colors, typography, spacing, radius, shadows, buttons, inputs, brand assets).
- `assets/` — brand mark (`logo-mark.svg`), wordmark (`wordmark.svg`), and the source product screenshot.
- `build/` — byte-for-byte copy of the source screenshot (`brand-screenshot.png`) for packaging/runtime use.
- `fonts/` — reserved; this system ships no web-font files and uses system stacks (SF Pro / PingFang SC / JetBrains Mono) declared in `colors_and_type.css`.
- `source_examples/` — high-signal reference component implementations (`OrgNode.jsx`, `CommandBar.jsx`).
- `ui_kits/app/` — a runnable React boss-workbench kit: `index.html` + 7 role-based components under `components/`.

## Source context

AgentCorp OS is an operations platform for the boss of an AI company. The boss creates AI Agent employees with product / engineering / design / marketing / customer-service / data / finance / legal capabilities, configures each Agent's skills, tools, permissions, memory, and KPIs, and orchestrates reporting relationships in a visual org chart. The boss issues goals through a task command deck; the platform auto-decomposes tasks, assigns them to Agents, tracks execution, and aggregates results and risks. The primary surface is a dark enterprise console with a four-zone shell: left navigation · center org-chart canvas · right detail inspector · bottom command deck + execution timeline.

Source evidence: `context/source-context.md` (no GitHub repositories, no local code folders linked); the brand screenshot `assets/agentcorp-os-dashboard.png` is the sole external evidence — every color token is sampled from it. Visual posture: charcoal-navy base, off-white text, a single restrained cyan accent, sparse status lights, high information density.

## When to use

- Generating AgentCorp OS or similar AI Ops / enterprise control-console dark workbench surfaces.
- Work that needs an org-chart canvas, agent detail inspector, task command deck, execution timeline, or data dashboard module.
- Any dark enterprise SaaS requiring restrained single-accent tokens, a four-zone shell, high density, and tabular numerics.
- Building dark enterprise **design** prototypes, production mockups, and interactive artifacts for AI company operations interfaces.

**Do not use for:** marketing landing pages, light consumer apps, mobile marketing states, or warm / illustrative styles.

## How to use

Before generating, read the package in order — `README.md` → `DESIGN.md` → `colors_and_type.css` → `preview/` → `assets/` → `build/` → `fonts/` → `source_examples/` → `ui_kits/app/` — so tokens, components, and brand assets are all in context.

1. Bind tokens via `<link rel="stylesheet" href="colors_and_type.css">`. Never hard-code hex.
2. For single components, reference `source_examples/`; for full-page composition, reference `ui_kits/app/components/App.jsx`.
3. Role-color mapping lives in `AgentCard.jsx` and `DESIGN.md` §2.
4. Hold the hard constraints: charcoal-navy base, a single cyan accent (≤2 uses per screen), an unbroken four-zone shell, and tabular monospace numerics.
5. Avoid anti-patterns (`DESIGN.md` §9): no marketing hero, no warm beige base, no decorative orbs, no overlapping elements, and never expose designer controls inside product UI.

## Design System Highlights

- **Color:** extreme pure-black canvas (`--ac-bg` `#000000`) with layered elevation lifting to `--ac-surface-4` `#1B2029` (wrap-style); a single decisive cyan accent `--ac-accent` `#23C7D9` that reads as neon on black; semantic status colors (success / warning / danger / blue) each with a `-soft` tint; nine Agent role tints.
- **Typography:** SF Pro Display + PingFang SC (display and body share a family — a deliberate tech/utility posture); JetBrains Mono for numerics and code; a fixed high-density scale (body 13px).
- **Layout:** a four-zone shell (sidebar 240px / inspector 360px / top bar 52px / command deck 132px); a 4px spacing baseline; restrained radii (card 8px / panel 14px / pill 999px).
- **Components:** four button types × three sizes; inputs with a 3px cyan focus glow; org nodes (role-color top bar + status light + task count); a command deck (controlled input + priority segmented control + live timeline).
- **Motion:** 120 / 200 / 320ms with `cubic-bezier(.4,0,.2,1)`; a global `prefers-reduced-motion` fallback.
