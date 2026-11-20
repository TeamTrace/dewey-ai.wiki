How to exercise Dewey before merging a change. Every command runs from the Dewey folder with the virtual environment turned on (your prompt starts with `(.venv)`).

## Testing without spending money

- **`search_archive` calls no language model.** It searches the index and returns article excerpts. With local search models (`EMBEDDING_PROVIDER=local` in `.env`), a search costs nothing.
- **What you can test for free:** importing, indexing with local models, and searching with topic, date and byline filters.
- **What costs money:** `ask_archive` and the demo page. Both send the question and the excerpts to the chat model (Claude, on the `anthropic` setup) to write a cited answer.

## Ask Dewey questions from Claude Code

If Dewey is registered as an MCP server in Claude Code (see `docs/MCP.md` in the repository), start Claude Code from the Dewey folder:

```bash
claude
```

Then ask in plain language. For example:
- "Search the archive for ghost guns."
- "What has Jane Doe written about school funding since 2020?" Use a real byline from your archive. Author filters need the whole name, but capital letters and extra spaces don't matter.
- "Find articles from 2019 about background checks."

## Run the setup wizard without changing anything

`--dry-run` asks every question but writes no `.env` and imports nothing. `--no-browser` stops it offering to open web pages.

```bash
python install.py --dry-run --no-browser
```

> [!NOTE]
> Keep `--no-browser`. Without it, on the `open` setup the dry run offers to download a model with Ollama, and really downloads it if you say yes. This is a known bug: [#17](https://github.com/TeamTrace/dewey-ai/issues/17).

## Run the automated tests

About 700 tests. They take under a minute and need no keys, network or database:

```bash
python -m unittest discover -s tests -t .
```

## Try a fresh import

A trial import of 20 articles from The Trace's public WordPress site. It needs no login, and the files it writes end in `-sample`:

```bash
python app/import_archive.py wordpress-api --site https://www.thetrace.org --limit 20
```

Then index what's in `data/`:

```bash
python app/setup_postgres.py
```

> [!NOTE]
> `--limit` reads from the *oldest* end of the archive. A 20-article trial shows you the first stories ever published, not a representative sample.

## Things worth checking by eye

From the 19 November 2026 test session:
- Does the wizard's Postgres question read clearly, now that it starts with "Do you have a Postgres database for Dewey?"
- In your terminal, does the wizard's highlight colour read as "current choice" rather than "warning"?
- When an answer cites both an outside source (a clipped report) and our own reporting, does it stay readable, and does it say which is which?

## Known limits to keep in mind

- **Everyone indexes their own copy.** In the local setup, each person downloads a 704 MB search model and spends their own computer's time building their index.
- **Outside sources raise the stakes for prompt injection.** An article can contain text that tries to give the AI instructions, for example to send the question to another website through an image link. Dewey treats article text as data, not instructions, and a test checks this. That safeguard matters more once the archive includes material from outside our own CMS.
- **Double-check "it doesn't work" results.** Three automated checks in the 19 November session reported failures that weren't real:
  - a test written for bash that was run in zsh;
  - a call with the wrong argument shape;
  - a misread server response.

  Confirm a negative result by hand before filing it.
