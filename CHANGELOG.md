# Changelog

All notable changes to **AI Token & Cost Tracker** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.1] - 2026-12-24

### Added
- **plan:** Track Cursor monthly credit pool and in-IDE On-Demand overage in Tab 1 and Pro reports.
- **models, sync:** Update Dec 2026 Paid API model catalog and add GDPR-clean opt-in catalog sync.
- **ui, ext:** Add IDE walkthrough, drift banner, and Paid API onboarding.
- **media, release:** Add hero workflow visual and SVG security guard.
- **ingestor:** Add bulkhead adapter isolation and schema-drift health.
- **seo:** Add validated Google Search Console meta verification support via SSoT metadata.

### Fixed
- **proxy:** Persist non-streaming API receipts before flushing body.

### Documentation
- **readme, seo:** Add 2-mode quickstart, Pro ROI, and GEO catalog fix.

## [1.2.0] - 2026-12-22

### Added
- **seo, geo:** Add SSoT SEO/GEO generator, static EN/DE showcase site with JSON-LD, llms.txt, OG social card, and Marketplace metadata optimization.
- **sync, ext:** Preserve multi-device cycle start dates via lossless 14-day rollups, IDE update resync, and official agy login onboarding.

### Changed
- **ui:** Simplify live quota cards to clean read-only automatic telemetry without redundant status pills.

### Fixed
- **quotas:** Unify discrete 7d/5h rolling cycles, per-pool idle honesty, canonical model weights, official agy CLI sync, and CHECKPOINT ingestion.

### Documentation
- **readme:** Document discrete rolling cycles, official agy CLI live quotas, CHECKPOINT capture, and automatic background calibration (EN/DE).

## [1.1.9] - 2026-12-15

### Added
- **sync, quotas:**
  - Enable zero-config multi-device sync, auto-calibrating quotas, and Antigravity CLI discovery.
  - Add zero-config multi-device sync, self-calibrating quotas, and inline anchor auto-drain.

### Changed
- Optimize end-to-end dashboard loading, tab/source switching, and WSL/SQLite I/O.

### Fixed
- **feedback:** Enable universal Cloudflare Worker relay delivery, honest fallback UX, and automatic secret redaction.

## [1.1.8] - 2026-11-27

### Added
- **quotas, ui:** Replace static plan token refs with live IDE quota rings and gold-framed Paid API limits.
- **export:** Add print-ready HTML/PDF client billing & audit reports, CLI export, and daemon hot-reload.

### Documentation
- **readme:** Expose annual, monthly, and lifetime Polar.sh checkout links.

## [1.1.7] - 2026-11-18

### Added
- Add in-app bug report & feedback system with 1-month Pro bounty workflow.

### Fixed
- **update:** Enforce semver-first backend/web resolution and auto-reload stale browser tabs on update.

### Documentation
- **readme:** Modernize README.md and README.de.md with user-centric structure and extension parity.

## [1.1.6] - 2026-11-15

### Added
- **ui:** Implement universal accessible multi-column sorting across all dashboard tables.

### Changed
- **settings:** Redesign settings modal into 4 accessible IDE-adaptive tabs and harden config/sync safety.
- **vscode-ext:** Restructure IDE quick menu into two-level categorized navigation and align command palette UX.
- **ui:**
  - Align chart cards with flex layout and add responsive Activity Matrix peak footer.
  - Standardize compact panel-banner layout and fix multi-source cycle cards.
  - Remove redundant sync popover from banner and consolidate diagnostics into settings.

### Fixed
- **ui:**
  - Clearly distinguish provider protocol metadata from action buttons.
  - Refine settings tabs layout, copy, accessibility, DE terminology, and API-Only sync isolation.

## [1.1.5] - 2026-11-15

### Added
- **pricing:** Update default paid API models to latest flagship catalog.

### Changed
- **ui:** Stretch SVG charts and source grids to full container width.

### Fixed
- **models:** Protect built-in pricing rules from deletion and auto-heal missing catalog defaults.
- **ingestor:** Resolve zero-token multi-IDE telemetry across Copilot JSONL deltas, Antigravity fallbacks, and all AI chat adapters.

## [1.1.4] - 2026-11-13

### Added
- **multi-ide:** Unify browser mixed-cycle analytics, detached shared daemon, and 30s pluginless IDE sync.

### Changed
- **ui:**
  - Unify Endpoints & Keys into native modal dialog and anchor export popovers.
  - Deduplicate Paid API model and provider action buttons.
- **web:** Replace Copy button label with copy icon in endpoints popover.

### Fixed
- **ui, licensing:** Eliminate dead controls, enforce Free quotas, and upgrade license/endpoint UX.
- **licensing:** Enforce Free-tier quotas consistently across settings, proxy, CLI, and UI.

## [1.1.3] - 2026-11-12

### Added
- Implement seamless update lifecycle and daemon version handshake.
- Add transparent background auto-refresh and relocate transcript resync to settings.
- **release:** Aggregate multiple commits of the same scope into nested changelog bullets.

### Changed
- **web:** Standardize symmetrical dropdown paddings and modern custom chevrons.

### Fixed
- Remove accidental stray character before doctype in index.html.

### Documentation
- Audit technical accuracy and synchronize CLI and API references.
- **agents:** Canonize automated conventional commits changelog workflow.

## [1.1.2] - 2026-11-11

### Added
- **licensing:** Introduce multi-tier subscriptions, background re-validation, and pricing selector.

### Changed
- **licensing, web:** Enforce UTC date bounds, badges, and add v1.1.1 changelog link.
- **web:** Standardize API Console button and add dynamic green/gold license styling.
- **ui, licensing:** Remove pseudo-quota labels, hide Pro badges for licensed tier, and elevate copy.
- **web:** Refine Pro badge design, soften upgrade notices.
- **vscode-ext:** Eliminate uppercase shouting and modernize status bar and dialog copywriting.
- **web, changelog:** Elevate table empty states copy and align changelog version SSoT.
- **web:** Modernize modal dialog copywriting and bilingual localization.
- **web, docs:** Modernize dashboard copywriting, bilingual localization, and documentation formatting.
- **vscode-ext:** Modernize quick pick menu copy and localization standards.


## [1.1.0] - 2026-11-09

### Added

- **vscode-ext, backend:** Add universal Multi-Extension AI Chat Plan & Session tracking (`PlanProviderAdapter`) for VS Code, VSCodium, and Windsurf (`google.google-antigravity`, `github.copilot-chat`, `anthropic.claude-code`, `openai.chatgpt`, `saoudrizwan.claude-dev` / `rooveterinaryinc.roo-cline` / `kilocode.kilo-code`, `continue.continue`) with combined `all` view and per-extension switcher.
- **plan-ingestor:** Enable deterministic token estimation (`is_estimated = 1`, `include_legacy_estimated_by_default: true`) by default alongside exact usage counters so status bar and Tab 1 charts never render empty for chat-only extensions.

## [1.0.2] - 2026-11-08

### Added

- **release:** Add automated multi-registry release pipeline and unify version SSoT.

### Fixed

- **backend, vscode-ext:** Eliminate file descriptor leaks and harden daemon lifecycle.

### Documentation

- **release:** Clarify Azure DevOps organization and VSCE_PAT setup steps in .env.release.example.

## [1.0.1] - 2026-11-07

### Added

- Zero-config self-contained backend auto-start on IDE startup with automatic Python 3 (`>= 3.10`) interpreter discovery and interactive interpreter selector (`aiTokenTracker.selectPython`).
- Integrated extension & daemon diagnostics output channel (`aiTokenTracker.showLogs`).
- Embedded full stdlib Python backend inside `.vsix` (`extension/backend/`) for standalone Marketplace and Open VSX installations.

### Fixed

- Escaped XML entities in `extension.vsixmanifest` and enforced strict Open Packaging Conventions (`[Content_Types].xml`) schema compliance.
- Rewrote relative repository image and documentation links to HTTPS URLs inside packaged `.vsix` archives for VS Code Marketplace and Open VSX rendering.
- Aligned Marketplace extension identifier (`VladyslavVitko.ai-token-cost-tracker`) across manifest, installer, and documentation.

## [1.0.0] - 2026-11-04

### Added

- Initial release of **AI Token & Cost Tracker** featuring the local Dual-Ledger Architecture (`127.0.0.1:8787`).
- Multi-Provider Paid LLM API Gateway supporting Google Gemini (incl. Gemini 4 Argon), Anthropic Claude, OpenAI, OpenRouter, and custom OpenAI/Anthropic-compatible endpoints.
- Strict IDE-isolated Subscription Plan analytics (`$0.00` extra cost) for Antigravity IDE and Cursor IDE via lifecycle hooks, transcript ingestion, and Cursor CSV import.
- Hardware-style Paid API safety switch (`LOCKED` by default), daily/monthly USD budget circuit breakers, and `chmod 0600` secret storage.
- Adaptive WCAG 2.2 AA / WAI-ARIA Dual-Tab Web Dashboard (`<dialog>`, Popover API, CSS `@container` queries) with full English and German (`EN` / `DE`) localization.

[1.2.1]: https://github.com/Vladyslav-Vitko/ai-token-tracker/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/Vladyslav-Vitko/ai-token-tracker/compare/v1.1.9...v1.2.0
[1.1.9]: https://github.com/Vladyslav-Vitko/ai-token-tracker/compare/v1.1.8...v1.1.9
[1.1.8]: https://github.com/Vladyslav-Vitko/ai-token-tracker/compare/v1.1.7...v1.1.8
[1.1.7]: https://github.com/Vladyslav-Vitko/ai-token-tracker/compare/v1.1.6...v1.1.7
[1.1.6]: https://github.com/Vladyslav-Vitko/ai-token-tracker/compare/v1.1.5...v1.1.6
[1.1.5]: https://github.com/Vladyslav-Vitko/ai-token-tracker/compare/v1.1.4...v1.1.5
[1.1.4]: https://github.com/Vladyslav-Vitko/ai-token-tracker/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/Vladyslav-Vitko/ai-token-tracker/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/Vladyslav-Vitko/ai-token-tracker/compare/v1.1.0...v1.1.2

[1.1.0]: https://github.com/Vladyslav-Vitko/ai-token-tracker/compare/v1.0.2...v1.1.0
[1.0.2]: https://github.com/Vladyslav-Vitko/ai-token-tracker/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/Vladyslav-Vitko/ai-token-tracker/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/Vladyslav-Vitko/ai-token-tracker/releases/tag/v1.0.0
