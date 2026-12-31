# UI Anti-Slop Audit — manual edition

[![skills.sh](https://skills.sh/b/WinSoftLabs30/ui-slop-audit-skill)](https://skills.sh/WinSoftLabs30/ui-slop-audit-skill)


Free agent skill. Audit a frontend project's UI by hand for "AI slop" signals, token drift
and accessibility basics, score it 0-100, and write a clean `DESIGN.md` token proposal. No
scripts and nothing to install beyond the skill file.

You shipped a vibe-coded app. It works, but something whispers "an AI made this":
purple-to-pink gradient, centered hero over three identical cards, emoji as icons, five fonts,
six blues, tiny buttons with no focus ring. This skill turns your agent into a designer who
walks the source files with a checklist, measures contrast with real WCAG math, and writes a
report you can act on instead of vague taste advice.

## What it does

1. Walks `.css`, `.scss`, `.tsx`, `.jsx` and `.html` files (skipping build folders) and
   gathers every hex colour, font family, radius and shadow already in use.
2. Runs 12 checks with fixed severities and caps:
   - **high:** `contrast-fail` — explicit hex text/background pairs below 4.5:1 in Tailwind
     classes, inline styles, CSS rules or `--text` / `--background` custom properties.
   - **medium:** `hardcoded-hex` (more than 5 raw hex in one file, high above 15; token
     definitions in tokens/globals files are exempt), `arbitrary-values`, `font-sprawl`,
     `missing-focus-style`.
   - **low:** `radius-sprawl`, `shadow-sprawl`, `slop-gradient`, `slop-hero-grid`,
     `emoji-icons`, `tiny-tap-target`, `missing-states`.
3. Checks contrast with the WCAG 2.x formula and worked examples (`#777777` on `#ffffff` is
   4.48:1, FAIL for AA normal; `#767676` is 4.54:1, PASS).
4. Scores findings: start at 100, subtract 20/10/5/2 per critical/high/medium/low finding,
   floor 0. Bands: **Polished** 90+, **Almost** 75+, **Needs work** 50+, **Slop** under 50.
5. Proposes `DESIGN.md`: `--color-background`, `--color-surface`, `--color-ink`,
   `--color-muted`, `--color-accent`, `--font-sans`, `--radius-*`, `--shadow-*`, and a
   replacement table raw value to token (max 30 rows).
6. Produces a fixed report: verdict, counts, findings table with `file:line` and one fix per
   row, top 5 fixes by points, suggested tokens, what was not checked, "No files were changed."

## Scoring at a glance

- **Polished** 90+ · **Almost** 75+ · **Needs work** 50+ · **Slop** under 50.
- Critical -20 (no current rule), high -10 (`contrast-fail`), medium -5, low -2, info 0.

## Install

```
npx skills add WinSoftLabs30/ui-slop-audit-skill
```

Copy `SKILL.md` into your agent's skills folder, for example
`.opencode/skills/ui-anti-slop-audit/SKILL.md` for OpenCode or
`.claude/skills/ui-anti-slop-audit/SKILL.md` for Claude Code, or install it from the Agensi
listing. The agent reads it at the start of the task.

## Use

Ask your agent one of these:

- "Audit my app's UI for AI slop and give me the score and findings table."
- "Check the contrast of my color palette and fix anything below AA."
- "Generate a DESIGN.md token set from the colors, fonts, radii and shadows in this project."

The agent reads the files, runs the checklist, writes `DESIGN.md` only if you ask, and
returns the report. Then ask it to apply the top fixes and re-run the checks.

## Manual vs paid

This free edition is the method, done by hand inside your agent's session: same 12 rules,
same WCAG math, same rubric, same report shape. The paid **UI Anti-Slop Audit** by
WinSoftLabs adds the deterministic zero-dependency CLI (`audit`, `contrast`, `tokens`),
exact two-decimal ratios, `--json` output, the `--min-score` CI gate with exit code 2,
generated `DESIGN.md`, shipped clean (100/100) and sloppy (0/100) fixtures, and a 126-test
suite. Start free; upgrade when you want repeatable machine output.

Paid edition on Agensi: [UI Anti-Slop Audit](https://www.agensi.io/r/WINSOFTLABS30?to=/skills/stop-your-app-looking-ai-made-ui-anti-slop-audit).

## Honest limits

- Text heuristics only: nothing is rendered or screenshotted, so responsive layout, real UX
  and copy quality are not checked.
- Only explicit hex pairs are measured; colours built from CSS variables or theme colours are
  not resolved.
- Focus detection relies on a `focus` utility in `className` or a `:focus` CSS rule; inline
  handlers and component libraries are not followed.
- Covers `.css .scss .tsx .jsx .html .htm` only; styled-components and theme configs are not
  parsed.
- Manual results depend on the agent following the checklist; the paid CLI always returns
  the same output for the same files.

## License

MIT No Attribution — see `LICENSE`. Copyright 2026 WinSoftLabs.
