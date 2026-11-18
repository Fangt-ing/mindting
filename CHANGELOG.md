# Changelog

All notable changes to Mindting (still called ai.team inside the app) are listed here, newest first. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/): `0.y.z` while the app is in its first development, with `-beta.N` before a version is final.

## [Unreleased]

## [0.1.0-beta.1] - 2026-11-18

The first public beta.

### Added

1. **A team of AI members from several apps:** Claude Code, Codex, and Gemini CLI, run with your own subscriptions, in the roles main, assistant, and bench.
2. **Team rounds:** one request to the main members, replies side by side, relays for review, automatic discussion up to a limit, and recorded decisions. While members reply, Send turns into Stop.
3. **Team sessions as plain Markdown files** on your PC, with team and project memory, session summaries, and search over everything the team did.
4. **Your own sessions in the team:** sessions you had in Claude Code, Codex, or Gemini CLI can be associated with a team session, so the team knows what came before.
5. **Permissions:** Read, Write, and Auto for the whole team, per role, or per member, using each member app's own modes. A Claude Code member in Ask or Accept edits asks you in the app before it edits or runs a command.
6. **Markdown as the member apps show it:** code highlighting, tables, math, and Mermaid diagrams.
7. **Settings and profiles:** a settings window, profiles, export and import, and a choice of the local address and port.
8. **Phone access,** off until you turn it on.

### Known limitations

1. The builds are not signed: Windows SmartScreen and macOS ask before the first start.
2. Codex and Gemini CLI members cannot ask for permission while they run for the team; they work within their sandbox instead.
3. The app's text is in English only.

[Unreleased]: https://github.com/Fangt-ing/mindting/compare/v0.1.0-beta.1...HEAD
[0.1.0-beta.1]: https://github.com/Fangt-ing/mindting/releases/tag/v0.1.0-beta.1
