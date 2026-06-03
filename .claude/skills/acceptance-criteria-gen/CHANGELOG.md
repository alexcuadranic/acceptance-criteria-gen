# Changelog

All notable changes to the **acceptance-criteria-gen** skill are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Skill-local `README.md` (copy of repository root documentation with paths relative to this folder).
- `CHANGELOG.md` for version history.

## [2.0] - 2026-05-27

### Added

- Four output formats: Gherkin (default), Rule-Oriented, Checklist, and Decision Table, plus hybrid combinations.
- Format selection workflow when the user does not specify a format.
- `Scenario Outline` (parameterized) patterns in all reference files (`web`, `api`, `mobile`, `integration`).
- Expanded `SKILL.md` generation process, clarifications, and format-specific guidance.
- Repository `README.md` with usage examples and expected output structure for each format.

### Changed

- Skill metadata `version` set to `2.0` and `argument-hint` updated for format options.
- Reference pattern files extended with additional templates alongside existing scenarios.

## [1.0] - 2026-05-27

### Added

- Initial `acceptance-criteria-gen` skill with Gherkin-focused acceptance criteria generation.
- `SKILL.md` with generation process for Web, API, Mobile, and Integration system types.
- Reference pattern libraries: `web-patterns.md`, `api-patterns.md`, `mobile-patterns.md`, `integration-patterns.md`.
- Repository `README.md` with basic usage and file overview.
