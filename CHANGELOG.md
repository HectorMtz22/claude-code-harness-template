# Changelog

All notable changes to the Claude Code harness template are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Releases are cut with `/harness-release` (`bin/harness release <level>`), which
rolls the **Unreleased** section below into a dated version heading and tags
`vX.Y.Z`. Add your in-flight changes under **Unreleased**.

## [Unreleased]

### Added

- **Obsidian Kanban tracker** (`tracker: obsidian-kanban`), now the default in
  `/harness-setup`. Issues are `<project_code>-<n>-<slug>.md` notes plus a
  Kanban board file in a folder outside the repo (typically a Syncthing-synced
  vault); the lane a card sits in is the issue's state. `.claude/tracker-format.md`
  (a synced file) documents the note, board, and "Done ← merged" formats, and the
  commands follow them literally. `/harness-bootstrap` creates the folder and board.
  `/task-implement` and `/task-run` start by moving merged PRs' cards to Done.

### Changed

- The Obsidian Kanban step mapping that was repeated in `/task-init`,
  `/issues-init`, `/task-implement`, and `/task-run` now lives once in
  `.claude/tracker-format.md` (*Tracker steps*).
- Every superpowers skill is named with its `superpowers:` prefix.
- `/task-init`, `/issues-init`, `/task-implement`, `/task-run`: the tracker
  section branches on `tracker:` (Obsidian Kanban vs. MCP trackers); the steps
  are tracker-neutral. Plane, Linear, and GitHub Issues work as before.
- The committed `.claude/tracker.md` example is now an Obsidian Kanban config.
  Consumers keep their own copy (it's `ignore`-tier), so existing Plane setups
  are unaffected by a sync.
- `sync pull` no longer clobbers harness files a consumer has customized: each
  `sync`-tier file is diffed against the locked baseline commit and **kept** when
  it was modified locally (only untouched files are overwritten). `sync plan`
  labels these `keep … (locally modified)` instead of `overwrite`. A repo with no
  lock yet (first sync) has no baseline, so overwrite stays the default there.

## [0.2.0] - 2026-07-10

### Added

- `/harness-sync` and `bin/harness sync plan|pull|push`: keep a consumer's copy
  of the harness in step with this template over a git remote named `harness`.
  `pull` overwrites `sync`-tier files from the latest `vX.Y.Z` tag and splices
  only the `HARNESS:BEGIN…END` block of `region`-tier files (preserving project
  content); `push` branches, commits the managed files, and opens a PR upstream.
- `.claude/harness.lock` recording a consumer's synced `version`/`commit`/`remote`.
- Region markers around the harness-managed blocks of `CLAUDE.md` and
  `.gitignore`, plus `harness-sync.md` added to the manifest (`sync` tier).
- Tested helpers behind sync: `region_splice`/`region_extract`, lock read/write,
  and latest-tag resolution (fetched into a private `refs/harness-remote/*`
  namespace so consumer tags never collide).

## [0.1.0] - 2026-07-08

### Added

- Harness versioning: a `VERSION` file, this `CHANGELOG.md`, and a
  `/harness-release` command backed by a tested `bin/harness` helper
  (semver bump, changelog roll, `git commit` + `git tag vX.Y.Z`).
- `.claude/harness-manifest` classifying every harness path as `sync`,
  `region`, or `ignore` — the basis for a future `/harness-sync`.
- `tests/test.sh`, the repo's first test harness (self-contained, no bats).
- Planning and building commands: `/task-init`, `/issues-init`,
  `/task-implement`, `/task-run`, plus tracker setup via `/harness-setup`
  and `/harness-bootstrap`.
