# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.4.1] - 2026-12-05

### Fixed

- The App Store keyword field is measured in characters, not UTF-8 bytes. Apple's limit is 100 characters per
  localization and accented or non-Latin letters count as one, so `audit`, `audit --fix` and the `push` limit check no
  longer reject a valid Turkish, Japanese, Korean or Thai field, and `--fix` now fills the whole field in those
  languages.

### Changed

- Library: the result of `pack()` reports the field size as `length` (was `bytes`).

## [0.4.0] - 2026-11-05

### Added

- Claude Code plugin and Gemini CLI extension: the repository installs as a plugin (`/plugin marketplace add
  searvia/searvia-cli`, then `/plugin install searvia@searvia`) or an extension (`gemini extensions install
  https://github.com/searvia/searvia-cli`) with every job skill and the Searvia MCP server.
- Six job skills: technical SEO fix plan, content refresh list, website competitor teardown, local SEO review, monthly
  client report and social content plan (19 in all).

### Changed

- Skills carry the job names the Searvia panel uses (`searvia-keyword-gap`, `searvia-rank-drop-investigation` …), so a
  skill copied from the panel replaces the same skill instead of adding a second one. Old folder names are gone.
- `searvia workspace` keeps the skills Searvia sends with the project id filled in and copies the bundled ones only when
  the server sends none; `--no-skills` skips both.

### Fixed

- Six skills had a description that strict YAML readers reject (a `:` inside an unquoted value), so some agents did not
  load them. Descriptions are quoted now and a test reads every skill header.

## [0.3.0] - 2026-11-04

### Added

- `searvia connect`: finds Claude Code, Codex, Gemini CLI, VS Code and Cursor on this computer and adds the Searvia MCP
  server to each, keeping the servers already there. Each agent signs in through the browser (OAuth), so no API key is
  stored. `--dry-run` shows what would change.

## [0.2.0] - 2026-10-29

### Added

- `searvia workspace`: writes a Claude Code workspace for a Searvia project (rules, client facts, goals, methods,
  workflow, wiki, log of applied and measured work, keyword / Search Console / site audit data, `.mcp.json` and the
  matching skills). Searvia's files are rewritten on every run; the user's files are written only when missing.

### Fixed

- Searvia tools whose result carries a note after the data (third-party text notice) are read correctly again;
  `projects`, `keywords` and the other Searvia commands failed with "find is not a function".

## [0.1.1] - 2026-10-25

### Changed

- Releases publish to npm from GitHub Actions with trusted publishing; the workflow skips versions already on npm.

### Added

- `skills/`: 12 ASO workflow skills (weekly review, metadata rewrite, keyword gap, competitor teardown, review
  replies, release check, rank drop, localization, screenshots, Apple Ads waste, AI visibility, market opportunity)
  for Claude Code, Codex, Cursor and other `SKILL.md` clients. They call the Searvia MCP server or fall back to
  `searvia mcp call`.

## [0.1.0] - 2026-10-24

### Added

- `init`, `doctor`: config files (`searvia.config.json` + git-ignored `.searvia/config.json`), detection of fastlane
  folders, `Appfile`, Gradle `applicationId` and `AuthKey_*.p8`.
- `pull` / `push`: App Store Connect (all localizations: name, subtitle, keywords, description, promotional text,
  What's New, URLs, copyright) and Google Play (title, short/full description, video, release notes) in fastlane
  deliver/supply layout, field-level diffs, `--create-locales`, `--create-version`.
- `audit`: offline ASO audit ported from Searvia's rule engine (UTF-8 byte keyword field, 160-character pool,
  repetition, filler per language, plurals, brands, category words, format, cross-locale overlap per storefront, Play
  density), `--fix` keyword packing, `--min-score` for CI.
- `screenshots upload|download|clear`: App Store screenshot sets (size detection and validation, reservation →
  upload operations → MD5 commit, checksum skip) and Google Play images.
- `build upload`: App Store Connect build upload API (`buildUploads`/`buildUploadFiles`), `--altool` fallback; Android
  App Bundles with resumable uploads.
- `release`, `status`, `submit [--cancel]`: end-to-end App Store submission through `reviewSubmissions` and Google Play
  edits with staged rollouts.
- `workflow run`: YAML/JSON step files for CI.
- Searvia connection over MCP: `login`, `logout`, `projects`, `keywords`, `research`, `popularity`, `suggest`, `mcp`.
- `--json` output and dry-run-by-default writes on every command.

### Known limitations

- App previews (videos), pricing/availability, in-app purchases and custom product pages are not managed yet.
- Apple marks the screenshot set resources as superseded by the App Asset Library; they still work today.
