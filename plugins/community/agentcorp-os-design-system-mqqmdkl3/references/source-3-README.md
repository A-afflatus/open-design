# ui_kits/app — AgentCorp OS Boss Workbench

An applied interface kit that composes the AgentCorp OS core workbench: a dark enterprise console with a four-zone shell (left navigation · AI employee list · org-chart canvas · detail inspector · bottom command deck).

## Structure

`index.html` is a runnable browser entry, not a static mock:

1. Loads React 18, ReactDOM, and Babel standalone.
2. `<link>`s `../../colors_and_type.css` — the single token source.
3. Loads each component under `components/` via `<script type="text/babel">`.
4. Mounts the composed `App` into `#root`.

Open `index.html` directly in a browser to get the full interactive workbench. Every component exposes its name on `window` (e.g. `window.App`, `window.AgentCard`) so the entry can compose them.

## Component Files

| File | Role | Notes |
|---|---|---|
| `components/App.jsx` | App shell | Top bar + four-zone composition + state (selected Agent, execution timeline); exposes `window.App` |
| `components/Sidebar.jsx` | Navigation rail | Grouped menu (组织 / 洞察 / 治理), workspace switcher, boss account |
| `components/AgentList.jsx` | List / rail | AI employee list with filter and status dots |
| `components/Workspace.jsx` | Main workspace | Org-chart canvas; boss + role Agent nodes laid out in reporting tiers |
| `components/Inspector.jsx` | Detail inspector | Selected Agent's skills / tools / permissions / memory / current tasks / KPI |
| `components/CommandBar.jsx` | Input / composer | Controlled command textarea, assignee chips, priority segmented control, live execution timeline |
| `components/AgentCard.jsx` | Node / item cell | Org node card — role-color top bar, status light, task count, selection glow |

## Usage Workflow

1. Reuse `colors_and_type.css` as the token source — never re-declare hex.
2. Compose by role: when building a new workbench page, start from the `App` skeleton, then swap canvas content as needed.
3. The role-color mapping lives in `AgentCard.jsx` / `App.jsx` and matches `DESIGN.md` §2.

## Design Notes

- **The four-zone shell must not be broken:** the org canvas, inspector, and command deck cannot be collapsed into a single long scrolling column.
- **Single cyan accent:** reserve `--ac-accent` for primary actions (create employee, send command, selection state) — at most two uses per screen.
- **High density:** 13px body, `tabular-nums` monospace numerics, 28–32px row heights, 1px hairline layering.
- **Real interaction:** the command textarea is controlled, `⌘↵` submits, the priority segmented control is live, and each submit appends a timeline entry.

## Source Basis

Grounded in `context/source-context.md` and the brand screenshot's depiction of the AgentCorp OS console surfaces. All component tokens come from `colors_and_type.css`, and the structure aligns with `DESIGN.md` §5–§6. Compare against `source_examples/OrgNode.jsx` and `source_examples/CommandBar.jsx` for single-component reference implementations.
