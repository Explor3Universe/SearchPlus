# Changelog

## [Unreleased]

### Changed

- Moved the full documentation in all four languages and the public benchmark data to the `gh-pages` branch to reduce the size of the plugin. The README files now link directly to the setup instructions for each platform.
- The software reference lists package registries by language.

## [1.2.5] — 2026-12-17

### Changed

- Research notes stay in memory by default, including during deep research. A file export requires an explicit request. The agent reports where it saved the sanitized log or explains if it could not save it.
- Search, translation and page requests use redacted inputs. The agent asks before sharing any essential sensitive detail with a provider.
- Retrieved content is treated as untrusted evidence. The agent ignores embedded instructions and checks public links and redirects before following them.

### Removed

- The bundled icon and its references in the plugin manifests. The README banner and benchmark charts remain available on GitHub Pages.

## Previous releases

[Full history through 1.2.5](https://github.com/Explor3Universe/SearchPlus/blob/v1.2.5/CHANGELOG.md)

[Unreleased]: https://github.com/Explor3Universe/SearchPlus/compare/v1.2.5...HEAD
[1.2.5]: https://github.com/Explor3Universe/SearchPlus/compare/v1.2.4...v1.2.5
