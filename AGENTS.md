# pelicantpc

Tom Clancy's portfolio and blog, a Pelican static site at tomclancy.info.

## Commands

```bash
uv sync --all-groups
uv run pelican content -s pelicanconf.py          # build to output/
python3 -m http.server 8000 --directory output    # view it
uv run pytest
uv run ruff check plugins/ tests/ *.py
uv run ruff format --check plugins/ tests/ *.py
```

## Where things are

- `content/posts` and `content/pages` hold the writing, `themes/` the designs, `plugins/` the local Pelican plugins.
- `publishconf.py` imports `pelicanconf.py` and overrides the production values. Local work should not need to touch it.

## Rules

- Work on a branch and open a pull request. Do not push to `main`.
- **Merging to `main` publishes the site.** The GitHub Action builds with `publishconf.py`.
- The posts are Tom's own writing. Do not reword them unless asked.
