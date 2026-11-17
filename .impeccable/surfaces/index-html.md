---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Panel de empleo (index.html)

Scope: the whole single-file panel (Inicio, Candidaturas, Radar, Mi perfil, Agente IA, modals). Mode: Operate. Build path: code-led.
Audience/job: Rafael alone, on a desktop PC in the morning, triaging the day's job offers fast, then tracking applications.
Constraints: Spanish copy; dark by default with optional light toggle; works on mobile; no frameworks; all existing functions preserved.
Memorable moment: clearing the morning's offers from the keyboard, and Ctrl+K jumping to any company.

## Direction contract

THESIS: A launcher-grade working panel: the morning is a keyboard-driven list you empty, not a dashboard of stat cards and grey tables. Refuses the default admin template (big metric cards, bordered card grid, generic blue accent).

OWN-WORLD: Raycast-pinned. Near-black violet-tinted ground with stacked raised layers and 1px light hairlines; one soft coral-to-violet glow behind the top of the viewport; coral (#ff6363) is the action and selection colour, violet its partner; fit states in green / amber / rose. Inter, compact density, tabular numerals, kbd chips as the recurring detail. Company tiles: initial on a hue derived from the company name. Authored stroke SVG icons only.

STORY: Rafael opens the panel, sees how many offers wait, clears them with S / A / E, and knows the rest lives in the Radar.

FIRST VIEWPORT: Top bar (mark, title, tab nav, Ctrl+K search trigger, theme toggle). Greeting line, then the "Ofertas de hoy" list panel full width with the first row selected; footer action bar with kbd hints; "Correo · próximamente" panel below.

FORM: Raycast launcher (user-pinned; position 1). Signature move: the command palette (Ctrl+K) plus the selected-row action bar. seed:7045b67f23355274 (roll run after the user pinned Raycast; the pinned direction stands).

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
