# Design

## Skill structure

- A core `SKILL.md` plus references for layout and type, optical adjustment, responsive and accessibility, component recipes, implementation, documents and field learnings. Section numbers stay stable. (skills/spacing-skill/SKILL.md, references/field-learnings.md)
- Install and ship the complete skill folder including references; references stay inside the folder and must exist. (skills/spacing-skill/SKILL.md, scripts/release.mjs)
- Keep the core lean; a lesson enters it only by generalizing. (references/field-learnings.md)
- The frontmatter name is `design-spacing-rhythm` and versions match across all manifests and the latest changelog entry. (scripts/release.mjs)

## Rules the skill's output follows

- Essential text stays complete, layouts reflow at 320 CSS px and survive text-spacing overrides, focus is visible and unclipped. (skills/spacing-skill/SKILL.md)
- Targets are at least 24x24 CSS px, and 44 or 48 for touch. (skills/spacing-skill/SKILL.md)
- Banned: uniform padding everywhere, magic numbers such as 13, 17 and 22, mixed scales, airy layout by default on dense data, equal margin above and below a heading, zero mobile margin, centring everything, undersized tap targets, cramming above the fold. (skills/spacing-skill/SKILL.md)
- Off-scale values are allowed only for hairlines, borders and optical nudges of at most 4 px. (skills/spacing-skill/SKILL.md)
- Use semantic tokens. (skills/spacing-skill/SKILL.md)
- Report real before and after numbers before calling alignment work done.

## Repository rules

- Node 22 and 24, no external dependencies in development scripts; English for code, documents, commits and release notes. (.github/CONTRIBUTING.md)
- Plugin limits: display name and short description at most 30 characters; at most 3 starter prompts of 128 characters. (scripts/release.mjs)
- README header: centred logo, centred `<h1>`, two centred badge rows at height 20.
- Show the seven skill badges (npm version, downloads, downloads per 30 days, Used by, skills.sh, views per 14 days, license); leave out any without data.

## Versioning

- Patch for fixes, minor for compatible additions; each change has a dated `CHANGELOG.md` entry, and the version command synchronizes the plugin manifests. (.github/CONTRIBUTING.md)
- Before committing run `npm test`, `npm run check` and `git diff --check`. (.github/CONTRIBUTING.md)

See also `.github/CONTRIBUTING.md` and `README.md`.
