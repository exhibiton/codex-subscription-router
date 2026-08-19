# Changelog

All notable changes follow [Keep a Changelog](https://keepachangelog.com/) and
this project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.1] - 2026-08-19

### Added

- One-command installer with safe source updates, prerequisite checks, signed
  rebuilds, recoverable upgrades, and automatic launch.
- Reset-aware routing that prioritizes weekly quota at risk of expiring and
  gives a bounded boost to subscriptions with banked usage resets.
- Compatibility with official ChatGPT `26.814.41407` build `6720`, including
  its revised profile, Plugins, updater, thread-summary, and Computer Use layouts.

### Fixed

- Ad-hoc builds now remove the team-restricted push-notification entitlement so
  macOS can launch the independently signed Electron runtime.
- Team-backed builds now read the Apple team identifier from the signing
  certificate instead of mistaking the certificate name suffix for the team.

## [0.1.0] - 2026-08-15

### Added

- Multi-subscription routing with quota-aware balancing and sticky threads.
- Account isolation, device-code sign-in, pooled usage, and quota failover.
- Native account menu, masked emails, plan labels, and profile photos.
- Combined Profile statistics with per-account selection.
- Account-scoped Apps and MCP connection state in Settings → Plugins.
- Per-account rate-limit reset selection and pooled depletion handling.
- Independently signed Appshots and Computer Use support.
- Fail-closed upstream compatibility checks and deepest-first nested helper signing.
- Loopback-only, token-authenticated diagnostic UI states.
- Source-only CI, draft release automation, security documentation, and smoke tests.

[Unreleased]: https://github.com/exhibiton/codex-subscription-router/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/exhibiton/codex-subscription-router/releases/tag/v0.1.1
[0.1.0]: https://github.com/exhibiton/codex-subscription-router/releases/tag/v0.1.0
