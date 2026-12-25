# Security

## Data and secrets

- The repository is public: no credentials, personal contact details, machine names or paths, or private project data, including in `docs/LEARNINGS.md`.
- Never commit a token. (README)
- Workflow secrets, by name only: `ANALYTICS_TOKEN`, `PERSONAL_WEB_DISPATCH_TOKEN`, and the built-in `GITHUB_TOKEN`. (.github/workflows)

## Packaging

- The npm package holds only the skill, manifests, user documents and licence; check it with `npm pack --dry-run`. (.github/CONTRIBUTING.md)
- The plugin ZIP excludes journals, development scripts, CI files, symlinks and credentials. (.github/CONTRIBUTING.md, README)
- The release script refuses `.env`, `node_modules`, `connector.json`, `*.pem`, `*.key` and symlinks as plugin inputs. (scripts/release.mjs)
- Packing requires a clean tree. (scripts/release.mjs)

## Permissions

- The standing journalling request covers only the maintainer's own work; it does not authorize editing another person's installation, fork or plugin cache. (references/field-learnings.md)
- For recipients, journalling does not authorize a version bump, source change, commit, push or publication; upstream contributions need a separate authorized pull request. (references/field-learnings.md)

## Release rules

- Wait for all six CI jobs on the exact commit before releasing. Release assets are the two ZIP files and `SHA256SUMS.txt`. (.github/CONTRIBUTING.md)
- Publish to npm through trusted publishing (OIDC) under the `@minhspark` scope, with no stored token and no `--provenance` flag.

## Not decided yet

- A private vulnerability reporting channel.
- Never move credentials or private project details into a lesson entry; record only what was changed and checked.

See also `.github/CONTRIBUTING.md`.
