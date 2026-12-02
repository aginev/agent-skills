# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.0] - 2026-12-02

### Added

- `prd` skill: write or update a product requirements document (PRD) for a feature through a one-question-at-a-time interview, with prototypes and an optional task split.

## [0.3.0] - 2026-10-14

### Added

- `commit` skill: split the working-tree changes into small, logical git commits, show the plan, and commit only after the user confirms.

## [0.2.0] - 2026-09-14

### Added

- `game-bitmap-font` skill: create and refine game bitmap fonts matched to a game's style and screenshot, including a BMFont descriptor, transparent PNG atlas, and visual preview.

## [0.1.0] - 2026-07-09

### Added

- `critically-evaluate` skill: get an adversarial second opinion on a design doc, ADR, RFC, spec, or plan by running OpenAI's Codex CLI against it, then having Claude critically review Codex's feedback point by point.
- `README.md` documenting the agent skills structure, available skills, installation via `npx skills add aginev/agent-skills`, and instructions for adding new skills.
- MIT `LICENSE`.
- `.gitignore` to exclude unnecessary files and directories.

[0.4.0]: https://github.com/aginev/agent-skills/releases/tag/v0.4.0
[0.3.0]: https://github.com/aginev/agent-skills/releases/tag/v0.3.0
[0.2.0]: https://github.com/aginev/agent-skills/releases/tag/v0.2.0
[0.1.0]: https://github.com/aginev/agent-skills/releases/tag/v0.1.0
