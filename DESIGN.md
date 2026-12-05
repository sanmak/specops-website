# SpecOps website — DESIGN.md

Direction: **"engineering document, not a pitch deck."** The page should read
like a well-kept design doc or a postmortem: dense where it matters, quiet
everywhere else, real artifacts instead of illustrations. The audience is
senior engineers who distrust marketing; restraint is the persuasion.

Not based on UXKIN reference sites (the UXKIN connection failed). Built from
the existing SpecOps brand (`logo.svg`) and the audience brief.

## Color

Brand colors kept from `logo.svg`: navy `#1a1a2e` / `#16213e`, coral `#e94560`.
Brand coral on white is 3.83:1, which fails text contrast, so a darker coral
carries text and buttons in light mode. Raw `#e94560` is used only for
non-text marks (bullets, rules, the logo).

| Token | Light | Dark | Role |
| --- | --- | --- | --- |
| `--bg` | `#f7f6f3` | `#0f1220` | Page background (warm paper / deep navy) |
| `--surface` | `#ffffff` | `#171a2b` | Cards, code panels, tables |
| `--surface-2` | `#efede8` | `#1d2135` | Alternate band, table header |
| `--border` | `#dedbd3` | `#2a2f47` | Hairlines, card borders |
| `--text` | `#16213e` | `#e8e6e1` | Body and headings (14.7:1 / 14.9:1) |
| `--text-muted` | `#55596b` | `#a8aaba` | Secondary text (6.4:1 / 7.5:1) |
| `--primary` | `#c2304c` | `#ff6b81` | Links, primary button fill, focus ring (5.1:1 / 6.3:1) |
| `--primary-ink` | `#ffffff` | `#0f1220` | Text on primary fill |
| `--mark` | `#e94560` | `#e94560` | Non-text accents only |
| `--ok` | `#1f7a4d` | `#5fd39a` | "Healthy", checked boxes |
| `--warn` | `#a35a00` | `#f2b35b` | "Warning" |
| `--drift` | `#c2304c` | `#ff6b81` | "Drift" (shares primary on purpose) |

No gradients on backgrounds or text. One accent color only.

## Typography

- **IBM Plex Sans** (headings + body), **IBM Plex Mono** (code, file names,
  labels). Self-hosted woff2, SIL OFL, no third-party font requests.
- Weights: 400, 600 (sans); 400, 500 (mono).
- Scale (rem / line-height): 0.8125/1.5 (mono label) · 0.9375/1.6 (small) ·
  1.0625/1.65 (body, 17px) · 1.25/1.45 (lead) · 1.5/1.3 (h3) · 2/1.2 (h2) ·
  clamp(2.25, 5vw, 3.5)/1.08 (h1).
- Body measure capped at 68ch.
- Section eyebrows: mono, uppercase, letter-spacing 0.08em, `--text-muted`,
  prefixed with a section number (`01 /`), like doc headings.

## Spacing

- 4px base: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128.
- Section padding: 96px desktop, 64px mobile.
- Content width 1120px; prose width 68ch.

## Shape and depth

- Radius: 4px (inputs, badges), 8px (cards, code panels). Nothing rounder.
- No shadows. Depth comes from borders and the surface/background step.

## Components

- **Button primary**: `--primary` fill, `--primary-ink` text, 600 weight, 44px
  min height. Hover: 8% darker (light) / lighter (dark). Focus: 2px
  `--primary` outline, 3px offset.
- **Button secondary**: transparent, 1px `--border`, `--text`. Hover: border
  `--text-muted`.
- **Quiet / link**: `--primary`, underline on hover and always inside prose.
- **Code panel**: `--surface`, 1px border, 8px radius, mono 0.875rem, a title
  bar showing a file path; copy button on install commands.
- **Status badge**: mono label, 4px radius, colored dot + word (never color
  alone).
- **Table**: hairline rows, header on `--surface-2`, horizontal scroll on
  small screens.
- **Nav**: logo + 4 anchors + GitHub button; collapses to logo + GitHub on
  narrow screens (no hamburger needed for a one-page site).
- **Footer**: plain links, license line.

## Imagery and icons

- No stock photos, no illustrations, no emoji. The "imagery" is real SpecOps
  output: excerpts of spec files from the public `.specops/` directory and
  real command output formats from the docs.
- Icons: none, except inline SVG for GitHub mark, copy and check.
- Logo: existing `logo.svg`, unchanged.
