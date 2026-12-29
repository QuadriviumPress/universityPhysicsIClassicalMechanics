# AGENTS.md

## Standard

<!-- Bindery standard -->
This book follows the [QuadriviumPress MyST baseline](https://github.com/QuadriviumPress/bindery/blob/main/doc/myst-baseline.md) and the [presentation skill](https://github.com/QuadriviumPress/bindery/blob/main/skills/quadrivium-myst-presentation/SKILL.md).

Run `npm ci` before using the shared tools. Both `build` and `check` run
`myst-tools check-site`. Keep the page slugs in `scripts/site-check.json`
aligned with the TOC when renaming pages. For reviewed JPEG photographs,
`npx myst-tools photos images/photo.jpg` writes a sibling AVIF. Preserve
the original and its attribution.
<!-- End Bindery standard -->

## Commands

```bash
npm run start
npm run build
npm run verify
npm run check
```

`npm run check` is the production-equivalent verification and HTML build.

## Intentional differences

- `verify` runs `myst-tools verify` and `myst-tools structure`.

## Presentation gap

Chapters 4–7 use `{exercise}` for the end-of-chapter problems, with `ch-N-problem-M` labels and an `:enumerator:` of `N.M`. Keep those labels, since they are published link targets. Chapters 1–3 and 9–13 still use `### Problem M` headings, and chapter 8 has run-in "Problem M" paragraphs. Convert them the same way, but keep `### Other questions` in chapter 13 as a heading outside the exercises.

The source supplies no answers to these problems, so do not add empty `{solution}` dropdowns. The `### Solution` headings belong to the worked examples. Keep those examples as visible, numbered sections, because the text cites their numbers.
