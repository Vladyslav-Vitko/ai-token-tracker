# Security Policy — AI Token & Cost Tracker

**Maintainer:** Vladyslav Vitko

---

## 1. Security Architecture & Local-First Threat Model

**AI Token & Cost Tracker** is engineered with **defense-in-depth** and **zero-trust cost protection** as core invariants:

1. **Loopback-Only Binding (`127.0.0.1:8787`):** The local HTTP dashboard and multi-provider reverse proxy bind strictly to `127.0.0.1` by default, never exposing local telemetry or proxy routes to your LAN or the public internet.
2. **Default-LOCKED Paid API Safety Switch (`paid_api_armed: false`):** Billable upstream API requests are rejected with `HTTP 403 PERMISSION_DENIED` (`$0.00` financial risk) unless you explicitly arm Paid API mode. Exhausting an included IDE subscription quota **never** falls back to paid API keys.
3. **Hard UTC Budget & Token Circuit Breakers:** Daily and monthly UTC USD and token limits are evaluated before forwarding upstream requests, blocking overages immediately with `HTTP 429 RESOURCE_EXHAUSTED`.
4. **Isolated `chmod 0600` Key Vault & Virtual Project Keys (`vkey`):** Upstream provider API keys reside exclusively in `~/.config/ai-token-tracker/config/secrets.json` (or local `config/secrets.json`) with POSIX `0600` owner-only permissions. IDE extensions, CLI tools, and SDKs authenticate locally with project-scoped virtual keys (`vkey::<project>::<token>`) validated in constant time (`hmac.compare_digest`).
5. **Zero External Runtime Dependencies (`0 pip` / `0 npm`):** Both the Python `>= 3.10` standard-library backend and vanilla HTML/CSS/JS frontend eliminate third-party package supply-chain risk.
6. **Web & Input Hardening:** Enforces strict Content-Security-Policy (`default-src 'self'` in browser, nonce-guarded in IDE Webviews), `X-Content-Type-Options: nosniff`, Origin rejection on administrative endpoints (`/api/admin/shutdown`), regex identifier sanitization, path-traversal guards, and automatic secret redaction in opt-in bug reports.
7. **GDPR / DSGVO Privacy by Default & Integrity-Verified Opt-In Catalog Sync:** Zero cloud telemetry. Optional multi-device sync hashes project identifiers with irreversible `SHA-256` (`proj-<hash>`) by default and never exports `secrets.json`, prompts, or source code. Optional model pricing catalog sync (`catalog_sync.auto_update: false` by default) performs a Zero-PII static HTTPS `GET` capped at `256 KB`, enforces canonical `SHA-256` integrity and a strict `BUILTIN_PROVIDERS` allowlist (preventing upstream URL redirection or key exfiltration), and never overwrites user-customized rates. See [PRIVACY.md](./PRIVACY.md) for full details.

---

## 2. Supported Versions

Security fixes are delivered continuously on the latest minor/patch release distributed via:
- [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=VladyslavVitko.ai-token-cost-tracker)
- [Open VSX Registry](https://open-vsx.org/extension/VladyslavVitko/ai-token-cost-tracker)
- [GitHub Releases](https://github.com/Vladyslav-Vitko/ai-token-tracker/releases/latest) (each `.vsix` includes a verifiable `.sha256` checksum file)

---

## 3. Reporting a Vulnerability

If you discover a security vulnerability, secret-handling bug, or cost-guard bypass:

- **Preferred (Private Disclosure):** Open a private GitHub Security Advisory at `https://github.com/Vladyslav-Vitko/ai-token-tracker/security/advisories/new`, or submit a redacted report through the in-app **Report Bug & Send Feedback** dialog (which automatically strips accidental API keys and tokens before leaving your device).
- **Non-Sensitive Bugs:** Open an issue at [GitHub Issues](https://github.com/Vladyslav-Vitko/ai-token-tracker/issues).
- **What to Include:** Affected version, host IDE/OS, minimal reproduction steps, and impact assessment. Please do **not** include real provider API keys, personal tokens, or private source code.
- **Response Target:** Confirmed vulnerability reports are acknowledged promptly and prioritized for a patched release; verified bug reports are eligible for a complimentary **1-Month Commercial Pro** bounty key.

---

## 4. Sicherheitsrichtlinie (Deutsch)

- **Lokale Isolation:** Der Daemon bindet standardmäßig ausschließlich an `127.0.0.1:8787` (Loopback). Es findet keinerlei Cloud-Telemetrie statt (Details siehe [PRIVACY.md](./PRIVACY.md)).
- **Kostenschutz ab Werk:** Kostenpflichtige API-Aufrufe sind standardmäßig gesperrt (`HTTP 403`, `$0.00` Risiko) und werden im freigegebenen Modus durch harte UTC-Tages-/Monatslimits (`HTTP 429`) abgesichert.
- **Schlüssel-Isolation (`chmod 0600`):** Echte Provider-API-Keys liegen ausschließlich lokal mit Dateirechten `0600` in `secrets.json`; Plugins und Skripte verwenden projektgebundene virtuelle Schlüssel (`vkey::<projekt>::<token>`).
- **Integritätsgeprüfter Opt-In Katalog-Sync:** Standardmäßig offline (`catalog_sync.auto_update: false`). Bei explizitem Abruf wird ausschließlich statisches HTTPS-JSON (`≤ 256 KB`) mit kanonischer `SHA-256`-Prüfung und strikter `BUILTIN_PROVIDERS`-Allowlist akzeptiert — eine Umleitung von Provider-URLs oder API-Keys ist technisch ausgeschlossen.
- **Sicherheitslücken melden:** Bitte melden Sie potenzielle Sicherheitslücken vertraulich über ein privates [GitHub Security Advisory](https://github.com/Vladyslav-Vitko/ai-token-tracker/security/advisories/new) oder über den integrierten Dialog **Bug melden & Feedback senden** (mit automatischer Schwärzung versehentlich eingefügter Schlüssel).
