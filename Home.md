Notes for the people building and testing Dewey at The Trace: how we work, how to test, and what we decided. Instructions for *using* Dewey live in the repository's docs, not here.

## What goes where

| Put it in… | when it… | for example |
|---|---|---|
| The repository's [`docs/`](https://github.com/TeamTrace/dewey-ai/tree/main/docs) folder and [README](https://github.com/TeamTrace/dewey-ai#readme) | ships with the code: something every Dewey user needs, that should be reviewed in a pull request and change in step with the code | the install guide, importer guide, connecting AI tools |
| [Issues](https://github.com/TeamTrace/dewey-ai/issues) | is a piece of work with an end: something to fix, build or decide | bugs, features, decisions to make |
| This wiki | is team knowledge that changes often and doesn't need code review | how we work, test runbooks, the decision log, meeting notes |

A quick test: if a stranger installing Dewey would need it, it belongs in `docs/`. If it's about how *we* run the project, it belongs here.

**Start here:** the [worklist (#27)](https://github.com/TeamTrace/dewey-ai/issues/27) lists what to fix next.

## Pages

- **[How we work](https://github.com/TeamTrace/dewey-ai/wiki/How-we-work)**: the loop for making a change, and the rules we learned the hard way.
- **[Testing Dewey](https://github.com/TeamTrace/dewey-ai/wiki/Testing-Dewey)**: a runbook for exercising Dewey, including how to test without spending money.
- **[Decision log](https://github.com/TeamTrace/dewey-ai/wiki/Decision-log)**: what we decided, when, and why.

## How this wiki works

If you've never used a GitHub wiki:

- **Editing.** Click **Edit** on any page, or **New Page** to add one. Pages are written in Markdown, like the README.
- **Edits go live straight away.** There are no pull requests and no review. That's the point: it's for things that change often.
- **Nothing is lost.** Every page keeps its full history (the "revisions" link under the page title), so any change can be compared or undone.
- **It's a git repository too.** The wiki lives in its own repository, separate from the code. You can clone it with `git clone https://github.com/TeamTrace/dewey-ai.wiki.git`, edit the files, and push. Each page is one `.md` file, and its file name is its title, with hyphens for spaces (`How-we-work.md` is "How we work").
- **Sidebar and footer.** The pages named `_Sidebar` and `_Footer` appear on every page.
- **Who can edit.** Only people with write access to the repository. That's GitHub's default for public wikis: Settings → Features → "Restrict editing to collaborators only".
- **Who can read.** Everyone. The repository is public, so its wiki is too. Search engines skip it (GitHub only lets them index wikis on repositories with 500 or more stars), but anyone with the link can read it.

> [!WARNING]
> Never put passwords, API keys, tokens, `.env` contents or unpublished reporting on a wiki page. Page history keeps everything, so deleting it later doesn't remove it.

---
_Pages started with [Claude Code](https://claude.com/claude-code) on 20 November 2026. Edit freely._
