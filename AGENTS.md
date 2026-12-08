# Notes for coding agents

`ultima-scraper-core` holds the small, stable contracts and helpers shared by
the UltimaScraper packages. UltimaScraper's notes (`../UltimaScraper/AGENTS.md`)
cover how the repositories fit together.

## Rules

- Core imports none of the other packages; they all import it. Its only
  dependency is `platformdirs`. Keep it that way.
- Add something here only once two packages need it. Runtime pieces (control
  plane, plugins, storage, workers) stay in their own packages.
- It ships `py.typed`, so public functions keep full annotations.
- Core has no `uv.lock`. The backend and DB archive allow `>=0.1,<1`, so a
  breaking change needs 1.0 and both updated.
- There are no tests here: UltimaScraper's `tests/` cover it.

## Working here

- More than one agent may edit this checkout at the same time. Commit only
  your own files (`git commit -- <paths>`); never commit, stash, revert or
  check out changes you didn't make. Prepare releases in a detached worktree
  from `origin/main`.
- Never log or print credentials, cookies, tokens or signed media URLs. Use
  made-up values in tests and docs (`192.0.2.x`, `example.test`).

## Releases

Tags and PyPI uploads need the maintainer's approval.

- A release is a "Release X.Y.Z" commit (the version in `pyproject.toml` and
  `uv lock`), then an annotated tag `vX.Y.Z` pushed to GitHub. `publish.yml`
  builds it with `uv build --no-sources` and publishes it to PyPI through
  trusted publishing.
- Order: DB archive and API, then the backend (raising its minimums), then
  UltimaScraper, which pins the release commits in
  `release/components.lock.json` for its images.
- Sibling packages come from git in `[tool.uv.sources]`. Plain `uv lock`
  keeps the commits already locked: use `uv lock -P <package>` to move one.
- A new third-party dependency breaks UltimaScraper's image build until this
  package is released and UltimaScraper is relocked.
