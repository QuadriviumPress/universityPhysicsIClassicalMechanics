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
npm run build:pdf
npm run build:docx
```

`npm run check` is the production-equivalent verification and HTML build.

## Intentional differences

- Print exports: `build:exports`, `build:pdf`, `build:docx`.

- `verify` runs `myst-tools verify` and `myst-tools structure`.

## Presentation gap

Each chapter opens with learning objectives. The new self-check uses
`N.0` and a linked dropdown solution. Keep it separate from the source problems.

End-of-chapter problems use `{exercise}` with `ch-N-problem-M` labels and an `:enumerator:` of `N.M`. Keep those labels, since they are published link targets. Prose links keep the source's wording, such as "Problem 1 from Chapter 3". `### Other questions` in chapter 13 is a heading outside the exercises.

The source supplies no answers to these problems, so do not add empty `{solution}` dropdowns. The `### Solution` headings belong to the worked examples. Keep those examples as visible, numbered sections, because the text cites their numbers.
