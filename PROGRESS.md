# Idea Launchpad progress

Last updated: 2026-12-06

## Done
- Claude connector (MCP at `/api/mcp`) can now **add ideas** (`add_idea`): text plus optional tags, project, next step, effort and priority. Merged to `main` and `claude/idea-launchpad-phone-app-duspw2` on 2026-12-06 (commit 8635a38). Install, Prisma generate, typecheck and build all passed.
- Netlify production branch is now `main` (the 2026-12-06 production deploy built from `main`, not the old phone-app branch).
- Daily idea digest scheduled task moved into the Claude Code chat that has the repo and connectors, so "add N" after a digest adds that idea with `add_idea`.

## In progress
- Nothing. (Old copy of the digest task deleted 2026-12-06 with Chris's OK.)

## Open branches
- `claude/idea-launchpad-phone-app-duspw2`: was the live branch; now equal to `main`. Can be deleted once Chris is sure Netlify deploys from `main`.
- `claude/add-idea-tool`: merged; can be deleted.

## Next 3 steps
1. Chris: if `add_idea` doesn't show in the Launchpad connector, disconnect and reconnect it in Settings > Connectors.
2. Tidy up: delete the two merged branches above.
3. Check that tomorrow's first digest (Dec 7, 6:42 AM Central) arrives in this chat.
