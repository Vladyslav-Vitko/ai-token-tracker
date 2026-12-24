
# Privacy Policy & Data Sovereignty (DSGVO / GDPR) — AI Token & Cost Tracker

**Author / Controller:** Vladyslav Vitko

---

## 1. Local-First Data Architecture (100% Local Processing)

**AI Token & Cost Tracker** is engineered as a **100% Local-First** developer utility and proxy gateway (`http://127.0.0.1:8787`):

1. **Zero Cloud Telemetry:** The extension and local Python daemon do **not** collect, transmit, or store any usage analytics, crash reports, prompts, completions, source code, or repository names on any server controlled by Vladyslav Vitko.
2. **Local SQLite Storage:** All token counters, live IDE quota percentages (`plan_live_quotas`), request metadata, and project cost ledgers are stored strictly on your local disk (`~/.config/ai-token-tracker/usage.sqlite3` or the local `data/usage.sqlite3` folder). Read-only inspection of local IDE quota caches strictly excludes authentication tokens, cookies, OAuth credentials, and session secrets.
3. **Isolated API Keys (`chmod 0600`):** Your upstream LLM provider API keys (Google Gemini, Anthropic Claude, OpenAI, OpenRouter, or custom endpoints) are stored exclusively on your local filesystem (`secrets.json` with strict `0600` POSIX owner-only permissions) and are transmitted only directly from your machine to the respective upstream LLM provider you explicitly invoke.
4. **Zero-Config Automatic Multi-Device Account Sync (GDPR / DSGVO Privacy by Default):** When signed in across 2+ workstations, conflict-free anonymous usage summaries (`nodes/<device_id>.json` with irreversible `SHA-256` hashed project slugs `proj-<hash>` by default) are exchanged automatically via your IDE's built-in Settings/Account Sync (`globalState`) and/or a hidden local sync folder (`.ai-token-tracker` inside detected OneDrive, Google Drive, Dropbox, iCloud, Nextcloud, or Syncthing directories on your machine). Provider API keys (`secrets.json`), prompts, completions, source code, and local filesystem paths are **never** exported or transmitted to Vladyslav Vitko.

---

## 2. License Key Validation & Merchant of Record (Pro / Team Tier)

- **Free Community Edition & Offline Keys (`AITT1-...`):** Operate completely offline with zero external network requests for licensing.
- **Online Pro/Team License Keys (Polar.sh / Lemon Squeezy):** When you activate an online license key or when recurring subscriptions (Monthly / Annual) periodically verify renewal status, your local daemon sends a direct HTTPS request containing strictly the license key string and an anonymized local instance identifier (`hostname-ide`) to the Merchant of Record API (`api.polar.sh` or `api.lemonsqueezy.com`) to verify active billing validity. No prompts, source code, project names, or usage metrics are ever included in license verification requests.
- Payment processing, invoicing, and VAT/MwSt compliance are handled exclusively by the Merchant of Record (Polar.sh or Lemon Squeezy) under their respective GDPR-compliant privacy policies.

### 2.1 Voluntary User-Initiated Bug Reports & Feedback (Opt-In Only)

- If you explicitly open the **Report Bug & Send Feedback** dialog and click **Send Report** (or open a pre-filled GitHub Issue), only the description and optional contact handle you enter—along with an optional, previewable anonymized technical snapshot (`version`, `host_ide`, `ui_surface`, `os_platform`, `is_wsl`, `python_version`, `active_plan_surface`, `multi_device_sync_enabled`, `license_tier`)—are transmitted via an encrypted HTTPS stateless relay (Cloudflare Worker) to process your report and deliver your Bug Bounty Pro reward key.
- Before leaving your device (and again as defense-in-depth at the relay), accidental API keys, GitHub PATs, Bearer tokens, and offline license keys are automatically stripped and replaced with `[REDACTED_SECRET]`.
- For anti-spam protection, the relay hashes the connecting IP (`SHA-256`) strictly in ephemeral 10-minute edge rate-limit cache entries; raw IP addresses are **never** logged or written to bug reports.
- API keys, `secrets.json` contents, prompts, completions, source code, and project names are **never** included in diagnostic snapshots. If direct HTTPS delivery is unavailable (offline or corporate firewall), your text stays preserved locally with 1-click GitHub Issue and Markdown clipboard fallback options.

### 2.2 Optional Model Pricing Catalog Sync (Strict Opt-In · Offline by Default)

- **Privacy by Default (Art. 25 GDPR):** Automatic catalog updates are **disabled by default** (`catalog_sync.auto_update: false`), meaning zero unsolicited outbound requests occur on fresh installations or air-gapped machines.
- **Zero-PII Static HTTPS GET:** Only when you explicitly click **Check Updates** (Tab 2 / Settings), execute `tracker-cli sync-catalog`, or opt in to weekly checks does the local daemon send a plain static HTTPS `GET` to `https://vladyslav-vitko.github.io/ai-token-tracker/catalog/v1/models.json` (or your configured Enterprise intranet URL) with `Accept: application/json`, optional `If-None-Match`, and generic `User-Agent: ai-token-tracker` (legal basis: Art. 6(1)(a) GDPR). No cookies, API keys, license keys, device IDs, project names, or usage metrics are ever transmitted.

---

## 3. Datenschutzerklärung (Deutsch — DSGVO)

### 3.1 Grundsatz: 100% Lokale Datenverarbeitung

**AI Token & Cost Tracker** arbeitet vollständig lokal auf Ihrem Endgerät (`127.0.0.1:8787`). Weder Prompts noch Antworten, Quellcode, Projektnamen oder API-Schlüssel werden an den Entwickler (**Vladyslav Vitko**) übertragen.

### 3.2 Lokale Speicherung

- **Datenbank:** Alle Token-, Live-Quota- (`plan_live_quotas`) und Kostenstatistiken werden ausschließlich lokal in einer SQLite-Datenbank (`usage.sqlite3`) auf Ihrem Computer gespeichert. Beim schreibgeschützten Auslesen lokaler IDE-Kontingentdaten werden Authentifizierungs-Tokens, Cookies, OAuth-Zugangsdaten und Sitzungsgeheimnisse strikt ausgeschlossen.
- **API-Schlüssel:** Ihre hinterlegten Provider-API-Keys werden lokal mit strikten Dateiberechtigungen (`chmod 0600`) in `secrets.json` gespeichert und nur bei expliziten API-Aufrufen direkt an den jeweiligen KI-Anbieter (Google, Anthropic, OpenAI, OpenRouter etc.) übermittelt.
- **Automatischer Multi-Geräte-Sync über eigenen IDE-/Cloud-Speicher (DSGVO Privacy by Default):** Beim Einsatz desselben Kontos auf mehreren Rechnern gleicht der Tracker automatisch konfliktfreie, anonyme Nutzungsdateien (`nodes/<device_id>.json`, standardmäßig mit `SHA-256`-gehashten Projektnamen `proj-<hash>`) über den IDE-eigenen Konten-Sync (`globalState`) und/oder einen lokalen `.ai-token-tracker`-Ordner in vorhandenen Cloud-Laufwerken (OneDrive, Google Drive, Dropbox, iCloud, Nextcloud, Syncthing) ab. API-Schlüssel (`secrets.json`), Prompts, Antworten, Quellcode und lokale Dateipfade verlassen **niemals** Ihren Rechner in Richtung Entwickler.

### 3.3 Lizenzprüfung & Zahlungsabwicklung

- Bei Nutzung von Offline-Lizenzschlüsseln (`AITT1-PRO-...`) findet keinerlei externe Kommunikation statt.
- Bei Aktivierung oder periodischer Verlängerungsprüfung (Auto-Renewal bei Monats- oder Jahresabonnements) eines über unseren Zahlungsabwickler (Merchant of Record: **Polar.sh** oder **Lemon Squeezy**) erworbenen Lizenzschlüssels wird ausschließlich der Lizenzschlüssel sowie eine lokale Instanz-Kennung zur Gültigkeitsbestätigung per HTTPS an die API des jeweiligen Zahlungsabwicklers übermittelt (Rechtsgrundlage: Art. 6 Abs. 1 lit. b DSGVO — Vertragserfüllung). Es werden zu keinem Zeitpunkt Projektdaten, Quellcodes, Prompts oder Nutzungsstatistiken übertragen.

### 3.4 Freiwillige Fehlermeldungen & Feedback (Opt-In)

- Nur wenn Sie aktiv den Dialog **Bug melden & Feedback senden** nutzen und ausdrücklich auf **Absenden** klicken (oder ein vorausgefülltes GitHub-Issue öffnen), werden Ihre eingegebene Beschreibung, Ihre optionale Kontaktangabe für die Bug-Bounty-Prämie sowie (falls aktiviert und in der Vorschau einsehbar) ein anonymisierter technischer System-Snapshot (`version`, `host_ide`, `ui_surface`, `os_platform`, `is_wsl`, `python_version`, `active_plan_surface`, `multi_device_sync_enabled`, `license_tier`) verschlüsselt per HTTPS über einen zustandslosen Relay-Dienst (Cloudflare Worker) übermittelt (Rechtsgrundlage: Art. 6 Abs. 1 lit. a/b DSGVO).
- Bereits vor dem Verlassen Ihres Geräts (und zusätzlich serverseitig als zweite Schutzschicht) werden versehentlich eingefügte API-Schlüssel, GitHub-Tokens, Bearer-Tokens und Lizenzschlüssel automatisch durch `[REDACTED_SECRET]` ersetzt.
- Zum Schutz vor Spam nutzt der Relay-Dienst ausschließlich einen flüchtigen `SHA-256`-Hash der IP-Adresse (10 Minuten Rate-Limit-Cache); Klartext-IP-Adressen werden **niemals** gespeichert oder in Fehlermeldungen aufgenommen.
- Es werden niemals API-Schlüssel, `secrets.json`-Inhalte, Prompts, Quellcode oder Projektnamen in Diagnoseberichte aufgenommen. Falls keine direkte HTTPS-Verbindung möglich ist (Offline/Firewall), bleibt Ihr Text lokal erhalten und lässt sich per 1-Klick-Fallback (GitHub-Issue oder Zwischenablage) übermitteln.

### 3.5 Optionaler Abgleich des Modell-Preiskatalogs (Strikter Opt-In · Standardmäßig Offline)

- **Datenschutz durch Voreinstellung (Art. 25 DSGVO):** Automatische Katalog-Prüfungen sind **standardmäßig deaktiviert** (`catalog_sync.auto_update: false`), sodass im Normal- oder Offline-Betrieb keinerlei ausgehende Anfragen stattfinden.
- **Zero-PII statisches HTTPS-GET:** Erst wenn Sie ausdrücklich auf **Katalog prüfen** klicken, `tracker-cli sync-catalog` ausführen oder die wöchentliche Prüfung per Opt-In aktivieren (Rechtsgrundlage: Art. 6 Abs. 1 lit. a DSGVO), lädt der lokale Daemon die statische Datei `https://vladyslav-vitko.github.io/ai-token-tracker/catalog/v1/models.json` (bzw. Ihre eigene Enterprise-Intranet-URL) ohne Cookies, API-Schlüssel, Lizenzschlüssel, Geräte-IDs, Projektnamen oder Nutzungsdaten.

### 3.6 Ihre Rechte nach DSGVO

Da sämtliche Nutzungsdaten ausschließlich lokal auf Ihrem eigenen Gerät gespeichert werden, haben Sie jederzeit die volle Kontrolle über Ihre Daten und können diese jederzeit durch Löschen der lokalen Datei `usage.sqlite3` bzw. `secrets.json` vollständig entfernen.
