---
name: UI Anti-Slop Audit (Manual Edition)
description: Audit a frontend project's UI by hand for AI-slop signals, design-token drift and accessibility basics (WCAG contrast, focus styles, tap targets, loading and error states), score it 0-100, and propose a clean DESIGN.md token set. Use when the user wants a UI quality or design-token review, a contrast check, or a pre-launch check for an AI-built app without installing a CLI.
---

# UI Anti-Slop Audit (manual edition)

This edition is the method, done by hand with the files, editor and terminal the host agent
already has. No scripts ship with it. The paid **UI Anti-Slop Audit** CLI by the same creator
(WinSoftLabs) automates every check with a score, a ratio command, a generated `DESIGN.md`
and tests. Use it when a vibe-coded app "looks AI-made", needs a token cleanup or contrast
check, or wants a UI gate before launch. Read-only unless the user asks for fixes.

## Workflow

1. **Collect the files.** Read `.css .scss .tsx .jsx .html .htm` under the project folder;
   skip `node_modules .git dist build .next out coverage`. No lockfiles or binaries.
2. **Gather raw values.** Hex colours (with counts), font families (CSS `font-family`,
   `next/font` imports, Google Fonts links, `font-[Family]`), radii (`border-radius`,
   `--radius-*`, `rounded-*`) and `box-shadow` declarations.
3. **Run the 12 checks below.** Each finding is a **signal** from a text pattern, not proof
   of ugliness: record rule, severity, `file:line`, signal and one exact fix, within the cap.
   Confirm by eye before calling something a problem.
4. **Score the findings** with the rubric. Never invent a score you did not compute.
5. **Propose tokens** from the discovered values as a `DESIGN.md`; show it, do not rewrite
   the user's stylesheet unless asked.
6. **Report honestly**: verdict, findings table, top fixes by points, tokens, what was not
   checked. If you fixed code afterwards, re-score and state what remains.

## Checklist (12 checks)

| Rule | Severity | Cap | Trigger | Fix |
| --- | --- | ---: | --- | --- |
| `contrast-fail` | high | 5 | Explicit hex pair below 4.5:1: `bg-[#…]` + `text-[#…]` in one className; `color` + `backgroundColor` in one inline style; `color:` + `background(-color):` in one CSS rule; `--text`/`--foreground`/`--color-text` + `--background`/`--bg`/`--color-bg`. | Darken text or lighten background to 4.5:1 (7:1 AAA); prefer `--color-ink` on `--color-background`. |
| `hardcoded-hex` | medium (>5 per file), high (>15) | 3 | More than 5 raw hex in one file. `--*:` lines in a `tokens`/`globals`/`variables`/`theme` file are token definitions, not findings. | Replace with DESIGN.md tokens (`var(--color-…)`). |
| `arbitrary-values` | medium | 1 | More than 5 `p-[ m-[ w-[ h-[ text-[ rounded-[ gap-[ top-[` values containing `px`/`rem`, project-wide. | Nearest scale class (`p-4`, `w-80`, `text-sm`, `rounded-lg`) or a token like `w-[var(--size-sidebar)]`. |
| `font-sprawl` | medium | 1 | More than 2 non-generic families: primary of each CSS stack, `next/font` named imports, Google Fonts URL families, `font-[Family]`. Ignore `sans-serif`, `serif`, `monospace`, `system-ui` and similar. | One sans as `--font-sans`, at most one display/serif family; delete the rest. |
| `radius-sprawl` | low | 1 | More than 3 distinct radii from `border-radius` / `--radius-*` plus `rounded-*` sizes (`sm` 0.125rem, default 0.25rem, `md` 0.375rem, `lg` 0.5rem, `xl` 0.75rem, `2xl` 1rem, `3xl` 1.5rem, `full` 9999px). Ignore zero and `rounded-none`. | Pick three radius tokens and map values to them. |
| `shadow-sprawl` | low | 1 | More than 3 distinct `box-shadow` / `--shadow-*` declarations (normalise case and whitespace; ignore `none`). | Name three elevation tokens (`--shadow-sm/md/lg`) and reuse them. |
| `slop-gradient` | low | 3 | Tailwind `bg-gradient-*`/`bg-linear-*` with `from-(purple\|violet\|indigo\|fuchsia\|pink)-<n>` on one element, or a CSS `linear-gradient()` with a hex in the purple/pink hue band (about 228°-345°). | Drop the gradient; use one flat surface and the single `--color-accent`. |
| `slop-hero-grid` | low | 3 | `text-center` within ~300 characters of an `<h1` and a `grid-cols-3` (including `md:grid-cols-3`) in one file. | Left-align the hero or use 2 or 4 columns with real hierarchy. |
| `emoji-icons` | low | 3 | Emoji in TSX/JSX/HTML text or strings; one finding per file. Ignore ©, ®, ™ and CSS `content`. | Icon component (lucide-react, heroicons) or plain text. |
| `missing-focus-style` | medium | 5 | `<button` `<a` `<input` `<select` `<textarea` in TSX/JSX with no `focus` in className and no `:focus` CSS rule in the project. Skip hidden inputs and disabled controls. | Add `focus-visible:ring-2 focus-visible:ring-[var(--color-accent)]` (plus outline-none/offset-2) or a global `:focus-visible` rule. |
| `tiny-tap-target` | low | 3 | Button/link className with `h-<n>`/`w-<n>` below 8, or `p-0.5`/`p-1` (strip variant prefixes like `hover:`). | `h-11`/`w-11` (44px) for icon buttons; `min-h-11 px-4 py-2` for text buttons and links. |
| `missing-states` | low | 3 | TSX/JSX using `fetch(`, `await db`, `supabase` or `useEffect(` with no `loading`/`skeleton`/`error` text and no `loading.tsx`/`loading.jsx`/`error.tsx`/`error.jsx` beside it. | Loading boolean/skeleton plus try-catch error UI, or `loading.tsx` and `error.tsx` in the route folder. |

Each finding: `{ rule, severity, file, line, message, fix }`; `file` is relative, `line` 1-based.

## WCAG contrast formula and worked examples

For each sRGB channel `c` (0-255), let `s = c / 255`. Linearise: `s / 12.92` when
`s <= 0.03928`, otherwise `((s + 0.055) / 1.055) ^ 2.4`.
Relative luminance `L = 0.2126 R + 0.7152 G + 0.0722 B`.
Ratio `= (L_lighter + 0.05) / (L_darker + 0.05)`, from 1:1 to 21:1.

| Pair | Ratio | AA normal 4.5 | AA large 3 | AAA normal 7 | AAA large 4.5 |
| --- | ---: | --- | --- | --- | --- |
| `#777777` on `#ffffff` | 4.48:1 | FAIL | PASS | FAIL | FAIL |
| `#767676` on `#ffffff` | 4.54:1 | PASS | PASS | FAIL | FAIL |
| `#aaaaaa` on `#ffffff` | 2.32:1 | FAIL | FAIL | FAIL | FAIL |
| `#000000` on `#ffffff` | 21.00:1 | PASS | PASS | PASS | PASS |
| `#ffffff` on `#8b5cf6` | 4.23:1 | FAIL | PASS | FAIL | FAIL |
| `#ffffff` on `#2563eb` | 5.17:1 | PASS | PASS | FAIL | PASS |

Display two decimals but compare the unrounded value: `#777777` on white is 4.4781, so it
shows 4.48 and FAILs AA normal. Only explicit hex pairs are measured; named, theme and
CSS-variable colours are not resolved.

## Scoring rubric and bands

Start at 100, subtract per reported finding, floor at 0.
Critical -20 (no current rule emits it), high -10, medium -5, low -2, info 0.
Bands: **Polished** 90+, **Almost** 75+, **Needs work** 50+, **Slop** under 50.
Example: 5 high contrast-fail (50) + 1 high hardcoded-hex (10) + 1 medium (5) + 1 low (2)
= 67 deducted -> 33/100, Slop.

## DESIGN.md proposal (by hand)

From the counted hex values pick `--color-background` (most common near-white neutral,
lightness 0.90+ and low chroma), `--color-ink` (most common dark, lightness 0.22 or lower),
`--color-accent` (most common saturated non-neutral), `--color-surface` (next most common
light), `--color-muted` (most common remaining mid-tone neutral). Ties: frequency, then
lightest for background/surface, darkest for ink, most saturated for accent. Fallbacks:
`#ffffff`, `#111827`, `#f3f4f6`, `#2563eb`, `#6b7280`. `--font-sans`: most common non-generic
family + safe fallback, else `ui-sans-serif, system-ui, sans-serif`. `--radius-sm/md/lg/…`
smallest to largest; `--shadow-sm/md/lg/…` most common first. Write the `:root { … }` block,
discovered values with counts, a replacement table `Raw value | Replace with | Seen | Kind`
(max 30 rows, most frequent first, state hidden count) and usage notes. No timestamps.

## Report template

```markdown
# UI Anti-Slop Audit — <project>

**Verdict: <Band> — <score>/100.**

<files> file(s) checked, <skipped> skipped; n critical, n high, n medium, n low, n info finding(s).

## Findings

| Severity | Rule | Where | Signal | Fix |
| --- | --- | --- | --- | --- |
| high | `contrast-fail` | `app/page.tsx:27` | text #ffffff on #777777 is 4.48:1 | Darken text or lighten background to 4.5:1. |

## Top 5 fixes by points

1. **50 pts · 5 finding(s) · high** — `contrast-fail` (first at `app/page.tsx:27`): ...

## Suggested tokens

Colours, `--font-sans`, radii, shadows, replacement table (or attach DESIGN.md).

## What was not checked

- Rendered pixels, real UX, responsive breakpoints and copy quality.
- Runtime behaviour, dark-mode parity, computed theme colours.

No files were changed.
```

## Hard rules

- Never edit the UI in the same step as an audit without showing findings first.
- Never claim the UI "looks good" because the score is high; you did not see it rendered.
- Do not guess colours; only explicit hex pairs are measured. Name false positives (a
  `rounded` word in prose, a genuinely centered heading) and move on.
- Do not add dependencies or redesign the brand to raise the score.
- Do not invent a score, ratio or line number. If you checked only part of the list, say so.
  Never report a finding without one concrete fix.

## Honest limits

- Text heuristics only: no rendered pixels, responsive layout, UX or copy review.
- Only `.css .scss .tsx .jsx .html .htm`; styled-components, plain `.ts` style objects and
  Tailwind config themes are not parsed.
- Focus detection is `focus` in `className` or a `:focus` CSS rule; inline `onFocus` and
  component libraries are not followed.
- Manual results depend on the agent following the checklist; two agents can score the same
  project differently.

## Paid edition

The paid **UI Anti-Slop Audit** by WinSoftLabs automates this checklist: a zero-dependency
CLI (`audit --dir <project> [--json] [--min-score 85] [--out report.md]`,
`contrast --fg "#777777" --bg "#ffffff"`, `tokens --dir <project> --out DESIGN.md`), exact
WCAG math, deterministic reports, the `--min-score` CI gate, clean/sloppy fixtures and tests.
Ask the creator on Agensi for the paid edition.
