# Changelog

All notable changes to Darb are documented in this file.

## [Unreleased]

### Added

- MIT license and public open-source licensing/attribution.
- English `README.md` with full Arabic translation in `README.ar.md`.
- `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, and this changelog.
- GitHub Actions CI for backend formatting, linting, tests, and frontend
  type-checking/building.
- GitHub issue templates and pull request template.

### Changed

- Project and repository branding renamed from `System Drive` / `system_Drive`
  to **Darb** (`darb`).
- Tauri product names, bundle identifiers (`ly.darb.*`), window titles, and
  HTML page titles updated to Darb.
- Existing internal identifiers (`SystemDrive_*` component names and the
  `@system-drive/*` package scope) remain for compatibility with the current
  codebase.
- Clarified pricing and funding transparency in README and project metadata:
  free for drivers, intended to be funded only by voluntary donations; the
  subscription/exemption modules are retained from an earlier monthly-fee idea,
  paid MyPay activation is disabled, and pilot drivers use admin exemptions.
- Clarified that ride settlement is local-only in the first phase (cash, local
  transfer, or direct OnePay between rider and driver), with Libya first and
  expansion across Africa and other markets as a later goal.
- Documented the single-maintainer, milestone-based maintenance cadence and
  budget constraints behind access to paid developer tooling.
