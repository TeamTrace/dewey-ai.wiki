How a change gets from an idea into Dewey, and the rules behind it.

## The loop

1. **One ticket.** Every change starts as an [issue](https://github.com/TeamTrace/dewey-ai/issues) that says what "done" looks like. The pinned [worklist, #27](https://github.com/TeamTrace/dewey-ai/issues/27) shows the current order of work.
2. **One branch per ticket,** named after it: for example `15-azure-byline-description` for issue [#15](https://github.com/TeamTrace/dewey-ai/issues/15).
3. **One small pull request.** Write `Fixes #15` in its description, so merging it closes the ticket.
4. **Merged after you've run it.** Reading the diff isn't enough. Run the change the way a user would (see [Testing Dewey](https://github.com/TeamTrace/dewey-ai/wiki/Testing-Dewey)), then merge.

## Rules we learned the hard way

**Has this path actually run?** Every bug found in the 19 November 2026 test session was in code that had never been run:
- the setup wizard's Docker branch;
- the Ghost importer's tests;
- the `--byline-field` option;
- the "every article has the same byline" check.

None was found by reading a diff; all were found by running the code. So when a path has never run, write the test first, then the feature.

**Slice vertically, not in layers.** Build one thin piece that works from end to end. "Clip one URL and answer a question about it" touches the importer, the database schema, a prompt and a test, and it can ship. The first version of this fork was built in layers: all the providers, then all the importers, then all the deployment. It grew too big for anyone to review line by line.

**Keep the test archive small while iterating.** An index of 41 articles was enough to surface every problem found on 19 November. Re-indexing is the slow step, so don't import the whole archive to test a change.

**Keep commits small and separate.** Several of our fixes would help the original project too ([phillymedia/dewey-ai](https://github.com/phillymedia/dewey-ai), where this fork comes from). Small, single-purpose commits are what make it possible to offer them upstream later.

## Before you open a pull request

Run the same checks CI runs, from the Dewey folder with the virtual environment turned on.

Check for undefined names and unused imports:

```bash
ruff check app/ install.py tests/ --select F
```

Run the test suite (keep `-t .`: without it, two test folders shadow real packages):

```bash
python -m unittest discover -s tests -t .
```

If you changed Docker or Compose files, also validate the Compose file. The `--quiet` flag matters: without it, the command prints your `.env` secrets to the screen.

```bash
docker compose config --quiet
```

## Working with Claude Code

- **It acts as you.** Claude Code uses your own GitHub login, so its merges, issues and wiki edits show up under your name.
- **How to tell what it wrote.** Commits it makes end with a `Co-Authored-By: Claude …` line. Issues and pages it drafts say so in their last line.
- **Point `gh` at this repository.** In a clone of this fork, the `gh` command can default to the original project (`phillymedia/dewey-ai`), which would file issues and pull requests there. Run this once in your clone:

```bash
gh repo set-default TeamTrace/dewey-ai
```

## The commit message line

When Claude Code helps with a commit, the message ends with:

```text
Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

GitHub then shows Claude as a co-author on that commit. It still shows you as the person who merged it.
