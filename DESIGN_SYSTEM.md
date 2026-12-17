# Design System Lock — Brian Gachau Thuo Portfolio

**Project type:** Personal portfolio + résumé (two static pages: `index.html`, `resume.html`).
**Audience:** Recruiters, engineering hiring managers, collaborators evaluating technical credibility.

## Archetype

**Dark technical / glass-panel hybrid.** Near-black void background, a single emerald accent (no rainbow of accent colors), one glassmorphic panel (the hero code card, a real, linked source excerpt) as the one "signature" surface treatment, monospace reserved for structural/label text (eyebrows, meta, nav email) vs. sans for reading text. Rust-orange (`--rust`) is a *label* color, not a second brand accent: it marks Rust-specific things and nothing else. Deliberately not the "near-black + single neon accent" AI-slop default in look alone — it's differentiated by the glass hero card, the pill-shaped buttons, and mono-for-labels convention, which must all travel together wherever the palette does. If a future page uses the dark+emerald palette without the glass-card/mono-label pairing, it's drifted into the generic version of this look, not this system.

This is the **existing, already-implemented** system (`assets/css/style.css`) — this doc makes it explicit so `resume.html` (and anything built next) pulls from it instead of re-deriving it.

## Locked tokens

Source of truth: `assets/css/style.css` `:root`. Every page's inline `<style>` must declare the same values under the same names — never re-guess a hex.

### Color

| Token | Value | Use |
|---|---|---|
| `--bg-void` | `#070B14` | page background |
| `--bg-surface` | `#0F172A` | card/surface fill |
| `--bg-elevated` | `#151D2E` | hover/elevated surface, secondary button hover |
| `--charcoal` | `#1E293B` | tertiary surface (dividers, deep cards) |
| `--text` | `#F1F5F9` | primary text |
| `--text-muted` | `#94A3B8` | secondary text |
| `--text-dim` | `#64748B` | tertiary/meta text |
| `--emerald` | `#34D399` | primary accent (CTAs, section labels, links) |
| `--emerald-dark` | `#059669` | accent pressed/deep state |
| `--amber` | `#FBBF24` | secondary accent — used sparingly (one status dot, one semantic highlight) |
| `--rust` | `#F97316` | Rust signal accent — **only** Rust tags (`.tag-rust`), code-card keywords, principle numbers, the résumé's role title. Contrast 7.0 / 6.4 / 6.0 : 1 on void / surface / elevated. Print equivalent `#C2410C` (5.2 : 1 on white). Never for CTAs or links — emerald stays the action color. |
| `--border` | `rgba(148,163,184,.14)` | default hairline border |
| `--border-strong` | `rgba(148,163,184,.24)` | emphasized border (secondary button) |
| `--glow` | `rgba(52,211,153,.28)` | shadow glow behind primary CTA |

Print/light fallback (used only inside `@media print`): `#fff` bg, `#111827` text, `#374151` muted, `#4B5563` dim, `#D1D5DB` border. Not part of the on-screen system — don't pull these into a screen context.

### Type

- Sans: `-apple-system, BlinkMacSystemFont, "SF Pro Display", "SF Pro", "Segoe UI", Inter, Roboto, "Helvetica Neue", Arial, sans-serif` — body copy, headings.
- Mono: `ui-monospace, "SF Mono", SFMono-Regular, Menlo, Monaco, Consolas, monospace` — eyebrows/section labels, nav email, metadata (dates, tags), buttons that read as "system output" (e.g. the résumé's print button).
- Scale (snap to these, don't invent in-between sizes):

| Token | Size | Use |
|---|---|---|
| `--text-2xs` | 0.7rem | smallest meta (footer labels) |
| `--text-xs` | 0.75rem | eyebrow / section-label |
| `--text-sm` | 0.85rem | contact row, project meta |
| `--text-base` | 0.95rem | body copy, descriptions |
| `--text-md` | 1rem | lead paragraph / summary |
| `--text-lg` | 1.25rem | card titles, metric values (small) |
| `--text-xl` | `clamp(1.8rem, 4vw, 2.6rem)` | section titles |
| `--text-display` | `clamp(2.8rem, 7vw, 5rem)` | hero name only |

### Spacing

Scale: `0.25rem · 0.5rem · 0.75rem · 1rem · 1.25rem · 1.5rem · 2rem · 3rem · 4rem · 6rem`. Component padding/gap/margin values should land on one of these — no `0.4rem`/`0.9rem`/`1.75rem` one-offs going forward.

### Radius

- `--radius-sm`: 6px — small chips/badges, buttons that aren't pills
- `--radius-md`: 12px — cards, panels
- `--radius-lg`: 18px — large feature surfaces (glass hero card)
- `--radius-full`: 999px — pill buttons, dot indicators
- Circles (avatar/status dots) use `50%` — exception, not a violation.

### Motion

Hover-only micro-interactions: `transform: translateY(-2px)` + shadow/border-color transition, `0.18–0.25s ease`. No entrance/scroll animations, no auto-playing motion. (The hero card's float/sheen/pulse animations were removed in the senior-Rust pass: code has to stay readable. The ambient `.hero-glow` is the one remaining background motion and is disabled under `prefers-reduced-motion`.) `scroll-behavior: smooth` for anchor nav is the one exception (navigation, not decoration).

## Consistency audit — `resume.html` vs. lock (as of this pass)

| Issue | Found | Should be |
|---|---|---|
| Missing tokens | `resume.html` only declares 8 of the palette's tokens (no `--charcoal`, `--emerald-dark`, `--amber`, `--border-strong`, `--glow`) | Fine to omit truly unused ones, but any color it *does* use standalone must still reference a token, not a hardcoded hex |
| Hardcoded accent color | `.todo` rule used `#FBBF24` directly instead of `var(--amber)` | Fixed — now references the token (see below) |
| Radius drift | `.print-btn` and `.todo` used a bespoke `8px` radius not in the lock's scale (6/12/18/999) | Fixed — snapped to `var(--radius-sm)` (6px) |
| Dead CSS | `.todo` / `.print-btn` note-box rule has no matching element in the page anymore (the placeholder `<div class="todo">` was removed in an earlier edit) | Left in place but now token-correct; safe to delete next time the file is touched — flagging here rather than deleting unasked |
| Font stack | Sans stack drops `"SF Pro"` and `"Helvetica Neue"` compared to `index.html`'s | Minor; not fixed automatically — cosmetic-only difference in fallback fonts, doesn't change rendering in practice |

Fixes applied: `.todo`'s color and radius now pull from `--amber` and `--radius-sm` instead of hardcoded values, so the one remaining hardcoded pair in the file is gone.

## Follow-up audit — `index.html` / `assets/css/style.css`

Checked against the lock above: no inline styles (everything routes through the stylesheet, which is the token source), and the decorative `rgba()` glow/glass/shadow tints plus the `2px`/`50%` radius exceptions (underline end-cap, dots/circles) are legitimate, not violations. Fixed the internal drift found:

- **Type scale** — 10 rules used near-duplicate sizes between locked steps (`0.72/0.78/0.82/0.88/0.92/1.02/1.15rem`); snapped to the nearest step (`0.75/0.85/0.95/1/1.25rem`).
- **Spacing** — 9 rules used off-scale gap/padding values (`0.15/0.4/0.45/0.8/0.9/1.2/1.6/1.75/2.5rem`); snapped to the nearest step on `0.25/0.5/0.75/1/1.25/1.5/2/3/4/6rem`.

`#CBD5E1` (hardcoded gradient stop on `.hero-name`) was left as-is — a one-off gradient effect, not a palette substitute; call it out again if it gets reused elsewhere.

## Going forward

Any new component/page in this project should:
1. Reuse a color/size/radius from the tables above before introducing a new one.
2. If something genuinely isn't covered (a new semantic color, a new size), extend this file explicitly and say so in the same change — don't add it silently to one page's `<style>` only.

## Senior-Rust pass (Dec 2026)

- Added `--rust` (see Color). Documented here per the rule above.
- New components, all built from existing tokens: `.code-block` inside `.glass-card` (hand-rolled `.kw/.ty/.cm/.mu` spans, no highlighter library), `.project-points` (Problem / Decisions / Trade-off), `.also-built` / `.also-item`, `.principles` / `.principle`, `.tag-rust`.
- Removed: `.card-metric`, `.metric-*`, `cardFloat`, `cardFloatTablet`, `sheen` (no longer used).
- `resume.html`: dead `.todo` rule deleted; token block now matches `style.css` names/values (`--border` 0.14, `--border-strong` added, full font stacks); off-scale sizes snapped (`0.8→0.75`, `0.92→0.95`, `0.78→0.75`, `1.05→1`, `1.9→2rem`, `0.35/0.3/0.4→0.25/0.5rem`, `3.5/2.5→3/2rem`).
- Section rhythm alternates: hero → work (surface) → principles (void) → about (surface) → footer (void).
