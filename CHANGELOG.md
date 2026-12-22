# Changelog

Versions follow [Semantic Versioning](https://semver.org). While the
version is 0.x, a minor release (0.1 → 0.2) may change commands or options;
patch releases (0.1.0 → 0.1.1) only fix things. Work happens on the `dev`
branch: add changes under "Unreleased" as you make them. `scripts/release.sh`
dates that section and opens a pull request to `main`; once it is merged,
`scripts/release.sh tag` tags the release on `main`.

## Unreleased

## 0.7.11 (2026-12-22)

- Development dependency update: laravel/pint 1.32.3 → 1.33.0 (`composer.lock`, the code
  style checker used in development and CI). The supported range (`^1.18`) is unchanged.

## 0.7.10 (2026-12-22)

- Development dependency update: orchestra/testbench 11.3.1 → 11.5.0 (`composer.lock`,
  used by tests and CI), which also moves laravel/framework 13.46.0 → 13.48.0,
  guzzlehttp/guzzle 8.6.4 → 8.8.1 and other transitive packages in the lock file. The
  supported ranges (`^10.0|^11.0` for testbench, `^12.0|^13.0` for Laravel) are unchanged.

## 0.7.9 (2026-12-22)

- Development dependency update: symfony/finder 8.2.1 → 8.2.2 (`composer.lock`, used by
  tests and CI). The supported range (`^7.0|^8.0`) is unchanged.

## 0.7.8 (2026-12-22)

- CI update: the shivammathur/setup-php GitHub Action 2.40.0 → 2.41.0 (used by the tests
  and release workflows). No change to the package itself.

## 0.7.7 (2026-12-22)

- Development dependency update: pestphp/pest 5.3.7 → 5.4.0 (`composer.lock`, used by
  tests and CI), which also moves symfony/console, symfony/process and symfony/string
  8.2.0 → 8.2.1 and some transitive packages in the lock file. The supported ranges are
  unchanged.

## 0.7.6 (2026-12-21)

- Development dependency update: symfony/finder 8.2.0 → 8.2.1 (`composer.lock`, used by
  tests and CI; bug fixes in its .gitignore pattern matching). No change to the package's
  supported ranges.

## 0.7.5 (2026-12-09)

- Development dependency update: orchestra/testbench 11.3.0 → 11.3.1 (`composer.lock`,
  used by tests and CI), which also moves laravel/framework 13.45.0 → 13.46.0 and some
  transitive packages in the lock file. The supported ranges (`^10.0|^11.0` for
  testbench, `^12.0|^13.0` for Laravel) are unchanged.

## 0.7.4 (2026-12-09)

- Development dependency update: symfony/finder 8.1.11 → 8.2.0 (`composer.lock`, used by
  tests and CI). The supported range (`^7.0|^8.0`) is unchanged.
- Development dependency update: laravel/framework 13.42.0 → 13.45.0 (`composer.lock`).
  Closes GitHub's 14 security alerts, which were about the lock file only; the supported
  range (`^12.0|^13.0`) is unchanged. (Merged straight to `main` with this release, so it
  was missing from these notes at first.)

## 0.7.3 (2026-11-24)

- README shows a live example diagram (a SchemaSketch share link that updates when the
  diagram is edited).

## 0.7.2 (2026-11-17)

- The repository moved to the SchemaSketch organization on GitHub:
  https://github.com/SchemaSketch-dev/schemasketch-laravel (old links redirect). The
  `support` links in `composer.json` point there. No code changes.

## 0.7.1 (2026-11-15)

- Development dependency update: laravel/framework 13.39.0 → 13.42.0
  (lock file only; the package's supported Laravel versions are unchanged).

## 0.7.0 (2026-11-13)

- Requests to SchemaSketch now say they come from this package and which
  command sent them (`User-Agent: schemasketch-laravel/<version>`,
  `X-SchemaSketch-Action: schemasketch:diff`), so SchemaSketch can count
  which commands are used. No extra requests and no other data; see "What
  the package sends" in the README.

## 0.6.1 (2026-11-10)

- Maintenance: `symfony/finder` 8.1.11 in the package's own development
  lockfile (Dependabot). Nothing changes for apps that install the package.

## 0.6.0 (2026-11-10)

- New `diff --markdown`: prints the differences as a Markdown table (risky
  rows marked ⚠️) for a pull request comment. Same exit codes as `diff`.
  Names are escaped so they can't break the table or add HTML.
- New `schemasketch:status`: checks the token (and whether it's read-only),
  the linked diagram, the database and whether they're in step, with a fix
  for anything missing. Changes nothing. Exit codes match `diff` (0 in step,
  1 different, 2 not set up).

## 0.5.0 (2026-11-09)

- **Breaking:** `export` now saves the linked SchemaSketch diagram instead
  of reading the local database. It needs a token (read-only is enough) and
  a diagram (`SCHEMASKETCH_DIAGRAM` or `--diagram`). New format: `export dbml`
  saves the diagram's DBML exactly as written. Mermaid, PlantUML, Markdown
  blocks and `--check` work as before; `--connection` and `--no-models` are gone.
- **Breaking:** `pull --output` and `pull --dry-run` are removed. They now stop
  with a message pointing to `export dbml`, change nothing and exit with `1`.
  `pull` only sends the database to SchemaSketch.

## 0.4.0 (2026-11-09)

- New `schemasketch:export mermaid|plantuml`: draws your database as a
  Mermaid or PlantUML diagram, offline (no token, no network). With
  `--output=README.md` it keeps a diagram up to date inside a marked block
  of a Markdown file and leaves the rest alone; `--check` fails CI when the
  file is out of date. `.mmd`, `.mermaid` and `.puml` files are written whole.

## 0.3.2 (2026-11-03)

- Security: `pull`, `diff` and `push` no longer pass terminal control
  characters through to your screen. Names, notes and messages from a
  diagram, the database or the API could otherwise clear the screen, fake
  output or hide text. Such characters now show as visible escapes like
  `\x1B`; files are written unchanged, and `diff --json` stays valid JSON.

## 0.3.1 (2026-11-03)

- Security: `push` now escapes table, column, index and foreign key names
  everywhere it writes them into migrations, models and factories, and turns
  them into plain PHP names for classes and methods. Before, someone who
  could edit your diagram could put a name built to inject PHP code into
  the files `push` writes, which would run when you migrate or load them.
  Update if other people can edit your diagrams.

## 0.3.0 (2026-11-03)

- Renames: tables and columns renamed in SchemaSketch show as "Renamed" in
  `diff`, and `push` writes `Schema::rename` / `renameColumn` instead of a
  drop plus an add, so the data stays. Uses the `renamed_from` history the
  schema endpoint now returns.

## 0.2.0 (2026-11-02)

- `push --models` creates Eloquent models for new tables (fillable, casts,
  soft deletes, UUID keys, relationships) and adds new relationships to your
  existing models, without touching anything else in them.
- `push --factories` creates factories for the new models.
- New config: `models_namespace`, `factories_path`, `factories_namespace`.

## 0.1.1 (2026-10-30)

- Badges in the README: version, tests, downloads, PHP and Laravel versions, license, service status.

## 0.1.0 (2026-10-30)

First release.

- `schemasketch:pull` sends your database's schema to a diagram, including
  relationships your Eloquent models define without a foreign key. On a
  linked diagram it merges, keeping planned tables, notes, colors and
  groups.
- `schemasketch:diff` compares the diagram with your database. Exit codes
  0 (in step), 1 (different) and 2 (couldn't check) make it a CI step;
  `--json` for scripts.
- `schemasketch:push` turns the differences into one new migration with a
  matching `down()`. Asks before writing, and again if it drops anything.
  Never runs the migration.
- MySQL/MariaDB, PostgreSQL and SQLite; Laravel 12 and 13; PHP 8.2+.
