# Changelog

All notable changes to this project are documented in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.2.5] — 2026-12-17

### Changed

- Research notes stay in memory by default, including during deep research. A file export requires an explicit request. The agent reports where it saved the sanitized log or explains if it could not save it.
- Search, translation and page requests use redacted inputs. The agent asks before sharing any essential sensitive detail with a provider.
- Retrieved content is treated as untrusted evidence. The agent ignores embedded instructions and checks public links and redirects before following them.

### Removed

- The bundled icon and its references in the plugin manifests. The README banner and benchmark charts remain available on GitHub Pages.

## [1.2.4] — 2026-12-10

### Changed

- The README keeps the manual setup instructions for other agents and drops the external listing link.

## [1.2.3] — 2026-12-10

### Changed

- The plugin icon moved into the manifest folder, where the plugin directory reads it from. The image is unchanged, and the manifests point to the new location.

## [1.2.2] — 2026-12-10

### Changed

- The benchmark charts in `benchmark/README.md` are links to the project's GitHub Pages site instead of embedded images, so the plugin carries no pictures besides its icon.
- The README added manual setup instructions for other agents and linked the directory listing.

## [1.2.1] — 2026-12-05

### Fixed

- The portable `plugin.json` no longer has a top-level `logo` field, which the Agent Plugins 1.0.0 schema does not allow. The icon stays in the Claude Code, Cursor and Codex manifests.

## [1.2.0] — 2026-12-05

### Added

- Benchmark results in `benchmark/`: a blind benchmark of SearchPlus 1.1.1 (7 models at two effort levels, 9 questions, 252 graded answers without and with the skill), with the report and per-answer data; the charts are served from the project's GitHub Pages site.

### Changed

- The skill's `description` now says when to load it: before answering and before any web search of your own, even for a single fact on one official page.
- The core runs from a written plan: before the first search, one line per load-bearing claim (its owner, where the owner publishes changes, the counter-query); before the answer, a check of every line. The plan covers what the question takes for granted, every option the answer will present and every item the user asked about.
- Core rule 8, "Know when you are done": three checks close each load-bearing claim (the owner's page, the owner's changes and exceptions for the target date, one counter-query read through). It is a floor for short runs and a ceiling for long ones; saturation now governs discovery only.
- Cited means opened: a URL in the answer is a page opened in the session or is marked "(not opened)"; "confirmed" is written only next to an opened page. A search summary is neither a source nor a judge.
- Instructions and computed values are claims: commands, flags, config lines and menu paths are checked in the tool's own documentation or labeled "from memory, not run"; dates and day counts are recomputed.
- Forecasts and postponements: a future-tense statement is a forecast until the owner fixes an effective date; a change is tracked as announced → scheduled → in force, postponed or cancelled. Counter-queries gained slip words (delayed, postponed) and target-month queries.
- Unreadable pages are handled by the type of failure (403, script-only page, rate limit, composed address, binary PDF) with an ordered list of other routes; a failed fetch no longer ends the research, and the answer stays usable when the owner could not be read.
- "Not verified" labels a page that was tried and could not be opened, never a whole option or a requested item; unchecked details the user doesn't need are left out instead of being added "from memory".
- A workaround the provider neither documents nor forbids is presented as an option of its own, with its risk, below confirmed routes, instead of being dropped.
- The strictest-value rule now also covers a requirement value known only from memory or from one secondary source. The absence rule is scoped to things that have operated; whether something announced applies is decided by its effective date.
- The cause query is run when the owner does not explain a change; the research log goes to a file only when a file tool is available.
- The README pointed users of other agents to the SearchPlus directory listing for setup instructions.

### Removed

- The `evals/` suite. The benchmark is now kept private; its results are published in `benchmark/`.

## [1.1.1] — 2026-11-19

### Added

- Plugin icon for catalog listings (Claude Code, Cursor and Agent Plugins manifests).
- Cursor plugin manifest (`.cursor-plugin/plugin.json`).

## [1.1.0] — 2026-11-19

### Changed

- The skill moved from `searchplus/` to `skills/searchplus/`, the standard location other agents and catalogs look in.

### Added

- A portable `plugin.json` (Agent Plugins format), read by Codex and Antigravity.
- `gemini-extension.json`: SearchPlus installs as a Gemini CLI extension.
- README: install instructions for Codex, Gemini CLI and other agents via the skills CLI.
- README in Ukrainian and Hebrew.

## [1.0.0] — 2026-11-19

First release.

### Added

- The `searchplus` skill in English:
  - the core: seven steps that are never cut;
  - Law 0, the self-refutation duel: death and cause queries, the state owner and its layers, evidence binding, symmetric weighing and three verdicts;
  - Laws 1–3: query saturation, reformulation and the language matrix;
  - the research cycle, stop conditions, the answer standard and a 10-item pre-send checklist.
- References: `verification.md`, `query-arsenal.md`, `languages.md`, `verticals.md`, `log-template.md`.
- Claude Code plugin manifest and marketplace in `.claude-plugin/`: one-command install.
- An eval suite for `claude plugin eval` in `evals/`: 9 trigger cases and 9 behavior cases built from real test questions.
- README in English and Russian.
- License: Apache-2.0.

[Unreleased]: https://github.com/Explor3Universe/SearchPlus/compare/v1.2.5...HEAD
[1.2.5]: https://github.com/Explor3Universe/SearchPlus/compare/v1.2.4...v1.2.5
[1.2.4]: https://github.com/Explor3Universe/SearchPlus/compare/v1.2.3...v1.2.4
[1.2.3]: https://github.com/Explor3Universe/SearchPlus/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/Explor3Universe/SearchPlus/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/Explor3Universe/SearchPlus/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/Explor3Universe/SearchPlus/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/Explor3Universe/SearchPlus/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/Explor3Universe/SearchPlus/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/Explor3Universe/SearchPlus/releases/tag/v1.0.0
