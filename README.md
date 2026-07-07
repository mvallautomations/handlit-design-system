# handlit Design System

Design tokens, preview cards, and UI kit for **handlit** — Mishael Vallar's AI automations /
systems-builder business brand (sibling to the mid·voyage personal brand). Built 2026-07-07 from
the canonical branding guide `handlit-os/apps/handlit-landing/design.md` in the vault.

Spelled **handlit** — no apostrophe (naming ruling 2026-07-07).

## Importing into the Claude design app (claude.ai/design)

This repo is structured for the design app's GitHub import:

1. In claude.ai, open **Design** and choose **Import from GitHub**.
2. Point it at `mvallautomations/handlit-design-system` (main branch, repo root).
3. The Design System pane builds its cards from each preview HTML's first-line
   `<!-- @dsCard group="..." -->` marker; global tokens come from `colors_and_type.css`.

## Layout

| Path | What |
|---|---|
| `colors_and_type.css` | All tokens (dark Midnight default + light Parchment) and base classes (`.hl-btn`, `.ghost`, `.bracketed`, `.hl-card`, ...). |
| `preview/*.html` | Design System pane cards — colors, type, components, brand texture. |
| `ui_kits/landing/` | Full-page references: the live handlit landing page + the Speed-to-Lead case-study/demo page. |
| `design.md` | The written branding guide (source of truth for rules the CSS can't express). |

## Hard rules

- Dark (Midnight `#18171A`) is the default; light mode is Parchment `#EDEAE3` — never pure white.
- Turquoise `#4ECDC4` is handlit's signature and belongs to handlit ONLY.
- Ghost word: DM Serif Display **bold italic**, turquoise, exactly one per headline.
- Zero emojis; no icon libraries — inline SVG or unicode arrows only.
- Solo-founder voice: "I", never "we".
- Max 2 font families per asset (display+body; serif ghost and mono are accents).
