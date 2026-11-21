What we decided, when, and why. Newest first. Add an entry whenever a choice would surprise someone reading the code later.

Each entry: **the decision**, why we made it, and where it's recorded.

## 2026-11-20: Rewrite the docs for newcomers

**Decision.** Replace the long README with a short front page plus separate guides: installing, importing, choosing a setup, Azure, and a glossary. The guides *describe* each setup's costs, computer, accounts and moving parts side by side. They don't recommend one.

**Why.** The README had grown to about 4,300 words of dense text. The reader we're writing for has typed a few terminal commands but isn't confident. Some copy-paste commands also failed in zsh, the Mac's default shell.

**Where.** Pull request [#28](https://github.com/TeamTrace/dewey-ai/pull/28), on the `docs-readability` branch. Merge it once a few installs have been tested from it.

## 2026-11-20: Use GitHub Issues for the worklist

**Decision.** Turn on Issues for this repository. File the 19 November worklist, and the problems found while auditing the docs, as one issue each, with a pinned tracking issue showing the order of work.

**Why.** The one-ticket, one-branch, one-pull-request loop (see [How we work](https://github.com/TeamTrace/dewey-ai/wiki/How-we-work)) needs tickets that pull requests can close.

**Where.** Issues [#4](https://github.com/TeamTrace/dewey-ai/issues/4) to [#26](https://github.com/TeamTrace/dewey-ai/issues/26), ordered in the pinned worklist, [#27](https://github.com/TeamTrace/dewey-ai/issues/27).

## 2026-11-20: Merge the three stacked pull requests into main

**Decision.** Merge #1 (Claude + Postgres), then #2 (fully open setup, wizard, importers), then #3 (MCP server and deployment kit), in that order, as merge commits.

**Why.**
- Main was still identical to the original project, so this fork existed only as branches.
- #2 was about 23,000 lines and was never going to get a line-by-line review. Its assurance comes from about 700 tests and a full end-to-end run on real data.
- Waiting only made it staler: keeping work on top of it caused three rounds of merge conflicts in one day.

**Where.** Pull requests [#1](https://github.com/TeamTrace/dewey-ai/pull/1), [#2](https://github.com/TeamTrace/dewey-ai/pull/2) and [#3](https://github.com/TeamTrace/dewey-ai/pull/3).

## 2026-11-20: Merge the deployment kit now, decide what to keep later

**Decision.** Don't trim #3's deployment kit (Docker, Compose, Fly.io and Render files, and the deployment guide) before merging. File a ticket to decide what local-first keeps.

**Why.**
- Some of the kit is needed either way, notably the demo page's safety guard and its tests.
- Arguing about scope shouldn't block a merge.
- Deleting files later costs nothing.

**Where.** [#12](https://github.com/TeamTrace/dewey-ai/issues/12), "Local-first setup doesn't use most of the deployment kit".

## 2026-11-19: Local-first

**Decision.** Each person runs Dewey on their own computer, with Postgres in Docker, and connects their own AI tool (such as Claude Code) directly, rather than sharing one Dewey server.

**Why.**
- It removes the hardest parts of a shared server: no shared access token, no decision about exposing a server to the network, and no gap between who is asking and what the server knows about them.
- The cost is that everyone builds their own index: a 704 MB model download and some computer time each.
- With a clipper, each person's archive is partly personal anyway.

**Where.** The 19 November test and ticket handoff.
