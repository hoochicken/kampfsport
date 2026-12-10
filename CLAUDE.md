# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

The source of a German-language book series on martial arts ("Kampfsport – Rundumschlag"). It is built as an MkDocs site and published to GitHub Pages (https://hoochicken.github.io/kampfsport/index). Almost all work is writing and organising Markdown; there is very little code.

The MkDocs project lives in `dictionary/`. It started from the `peaceiris/mkdocs-material-boilerplate` template, which explains the leftover template files there (Dockerfile, netlify.toml, amplify.yml, renovate.json, .gitlab-ci.yml, the English half of `dictionary/README.md`).

## Commands

Run these from `dictionary/`:

```sh
pip install -r requirements.txt markdown-include   # markdown-include is NOT in requirements.txt but mkdocs.yml needs it
mkdocs serve                                       # live preview on http://127.0.0.1:8000
mkdocs build                                       # writes to dictionary/site/
python -m mkdocs gh-deploy                         # publish to GitHub Pages (how the author deploys)
```

Other ways to run it: `pipenv run serve` / `inv serve` (opens a browser through `tasks.py`), and `docker compose up` in `dictionary/` (dev server on :8000). The root `docker-compose.yml` serves the built `dictionary/site` with Apache on :9099 and the repo root on :9098.

There are no tests or linters. `test.py` at the root is empty.

## Content structure

- `dictionary/mkdocs.yml` sets `docs_dir: docs_sample`, so every page lives under `dictionary/docs_sample/`.
- The books are top-level folders with a leading underscore: `_buch1-theorie-kampfsportler`, `_buch2-trainingslehre`, `_buch3-praxis`. Each has an `einleitung.md`, a `zusammenfassung.md` and topic subfolders.
- `_archive/` holds old material and stays out of the nav. `assets/` holds the custom CSS/JS (MathJax, body-quotient calculator) that `extra_css`/`extra_javascript` load.
- `uebersicht.md` is the author's planning outline of chapters. `prompts.md` files are drafting prompts, not book content.
- File and folder names are lowercase and hyphenated, with umlauts transliterated (ä→ae, ö→oe, ü→ue, ß→ss), the same rule as `makeSafeName()` in `index.php`.
- `markdown_include` is enabled with `base_path: docs_sample`, so `{!path!}` includes resolve relative to `docs_sample/`.

### The `nav:` mirrors the folder structure, in reading order

When files or folders are added, moved or renamed, rebuild `nav:` in `dictionary/mkdocs.yml` so its hierarchy matches the tree under `docs_sample/`:
- One section per folder, using the folder name as-is (e.g. `"_buch3-praxis"` → `"kampfsport"`), nested to any depth.
- Order follows the book's reading order, which the author sets by hand (typically `einleitung` first, `zusammenfassung` last). It is not alphabetical. Keep the existing order and only slot new pages in where they belong in the content.
- Default page title = file name without `.md`, hyphens turned into spaces, first letter capitalised. The author sometimes edits titles by hand (e.g. "Randori, Sparring"), so keep existing titles.
- Leave out `_archive/` and `assets/`.

Don't take titles from the `# heading` inside the files: many are missing or don't match their file. Afterwards, check that every nav path exists. mkdocs only warns about missing pages; it doesn't fail the build.

`index.php` is an older helper that goes the other way. It reads the `###` headings and `*` bullets of `uebersicht.md`, creates stub `.md` files under `docs_sample/test/` (gitignored) and prints a matching `nav:` block.

## Writing style (from `dictionary/README.md`)

The book is meant as a practical reference you can train from, not a book to read cover to cover. Each section covers exactly one topic and should fit on a double page: compact text on the left, pictures and short explanations on the right. Write in German, briefly, directly, factually and practically: short paragraphs, clear headings, little running text, no repetition, no long theory or style debates. Many drafts are raw dictation with typos and lowercase sentence starts. Only clean them up when asked.

## Gotchas

- The GitHub Actions workflows are in `dictionary/.github/workflows/`, not the repo root, so GitHub never runs them. Deploying is manual with `gh-deploy`.
- `mkdocs.yml` uses `theme: readthedocs`, even though `mkdocs-material` is installed. The `palette`/`features` keys are Material options that readthedocs ignores.
- `dictionary/site/` is build output and gitignored. Don't edit it.
