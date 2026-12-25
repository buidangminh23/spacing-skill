# Product

## Who it is for

- Coding agents and their users doing layout, spacing and alignment work on interfaces and documents. (README, skills/spacing-skill/SKILL.md)

## The job

- One skill, installed as `design-spacing-rhythm`, that turns spacing into a measured system: read the layout, set the dials, derive one scale, let proximity carry meaning. (skills/spacing-skill/SKILL.md, references/field-learnings.md)

## Main flows

- Start with a Space Read line: surface, density word, dial values and one ratio or constraint. (skills/spacing-skill/SKILL.md)
- Detect the project's existing scale and conform to it before adding anything. (skills/spacing-skill/SKILL.md)
- Users change dials in conversation; they are never asked to edit the skill file. (skills/spacing-skill/SKILL.md)
- For the maintainer, each verified spacing adjustment is logged in `docs/LEARNINGS.md`; a `gap` or `refinement` that generalizes is distilled into the matching reference, with a changelog entry, version bump and release.

## Deliberately not done

- No rule fires automatically; every rule is applied in context. (skills/spacing-skill/SKILL.md)
- Recipients get no journal by default, and applying the skill never changes their installed copy. (references/field-learnings.md)
- The plugin needs no external service, login or MCP server. (README)
- No claim of a public ChatGPT directory listing before review. (README)

## Invariants

- Accessibility floors always win over preferences and field lessons.
- Only edits actually made, ideally seen rendered, are logged; no invented lessons. (references/field-learnings.md)
- Restate a rule in place; never add a second rule that says the same thing. (references/field-learnings.md)
- A change reaches installed agents only through a published release.
- The skill appears on the maintainer's website; `web-card.json` numbers must be measurable from the repository.

See also `README.md` and `.github/CONTRIBUTING.md`.
