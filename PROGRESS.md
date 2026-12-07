# Idea Launchpad progress

Last updated: 2026-12-07

## Done
- Claude connector (MCP at `/api/mcp`) can now **add ideas** (`add_idea`): text plus optional tags, project, next step, effort and priority. Merged to `main` and `claude/idea-launchpad-phone-app-duspw2` on 2026-12-06 (commit 8635a38). Install, Prisma generate, typecheck and build all passed.
- Netlify production branch is now `main` (the 2026-12-06 production deploy built from `main`, not the old phone-app branch).
- 2026-12-07: first digest ran in the new chat, and "add N" worked end to end with `add_idea` (no reconnect needed).
- Daily idea digest scheduled task moved into the Claude Code chat that has the repo and connectors, so "add N" after a digest adds that idea with `add_idea`.

## In progress
- Nothing. (Old copy of the digest task deleted 2026-12-06 with Chris's OK.)

## Open branches
- `claude/idea-launchpad-phone-app-duspw2`: was the live branch; now equal to `main`. Can be deleted once Chris is sure Netlify deploys from `main`.
- `claude/add-idea-tool`: merged; can be deleted.

## Next 3 steps
1. Tidy up: delete the two merged branches above.
2. Merge this branch's PROGRESS.md into `main` (needs a PR).
3. Keep using "add N" after each digest.
