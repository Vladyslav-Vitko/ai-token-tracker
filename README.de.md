🌐 **Language:** [English](./README.md) | **Deutsch**

# ⚡ AI Token & Cost Tracker v1.2.1

**Lokales Multi-Provider LLM-Gateway, projektgenaue Kostenabrechnung & IDE-isolierte Abo-Plan-Analytik**

[![Version](https://img.shields.io/badge/version-1.2.1-blue.svg)](https://github.com/Vladyslav-Vitko/ai-token-tracker/releases/latest)
[![VS Marketplace](https://img.shields.io/badge/VS%20Marketplace-Installieren-007ACC.svg)](https://marketplace.visualstudio.com/items?itemName=VladyslavVitko.ai-token-cost-tracker)
[![Open VSX](https://img.shields.io/badge/Open%20VSX-Installieren-a60ee5.svg)](https://open-vsx.org/extension/VladyslavVitko/ai-token-cost-tracker)
[![Python](<https://img.shields.io/badge/python-%3E%3D3.10%20(stdlib%20only)-3776AB.svg>)](#2-60-sekunden-schnellstart--installation)
[![Dependencies](<https://img.shields.io/badge/dependencies-zero%20(0%20pip%20%2F%200%20npm)-success.svg>)](#9-systemarchitektur-rest-api--sqlite-schema)
[![Security](<https://img.shields.io/badge/paid%20api-LOCKED%20by%20default-critical.svg>)](#5-zero-trust-kostenschutz--key-sicherheit)
[![Pro-Edition](<https://img.shields.io/badge/Pro--Edition-ab%202%2C08%20%24%2FMonat%20oder%20Lifetime%20(Polar.sh)-f59e0b.svg>)](#8-lizenzmodell-free-vs-pro--team-edition)

[**Aus VS Code Marketplace installieren**](https://marketplace.visualstudio.com/items?itemName=VladyslavVitko.ai-token-cost-tracker) · [**Aus Open VSX installieren**](https://open-vsx.org/extension/VladyslavVitko/ai-token-cost-tracker) · [**`.vsix`-Release herunterladen**](https://github.com/Vladyslav-Vitko/ai-token-tracker/releases/latest) · [**Produkt- & Doku-Website**](https://vladyslav-vitko.github.io/ai-token-tracker/de/) · [**60-Sekunden-Schnellstart**](#2-60-sekunden-schnellstart--installation) · [**Vergleich**](#12-objektiver-vergleich-mit-alternativen) · [**FAQ**](#11-haeufig-gestellte-fragen-faq) · [**Sicherheit**](./SECURITY.md) · [**`llms.txt`**](./llms.txt) · [**Changelog**](./CHANGELOG.md)

> **Ein lokaler Leitstand für alle KI-Coding-Tokens & API-Kosten:** **AI Token & Cost Tracker v1.2.1** erfasst Ihre **$0.00 IDE-Abo-Kontingente** (Cursor, GitHub Copilot, Claude Code, Antigravity IDE, OpenAI Codex, Cline, Continue) sofort ohne Konfiguration — und schützt Ihre **Paid-API-Budgets** (Google Gemini, Anthropic Claude, OpenAI, OpenRouter, DeepSeek, Ollama) durch einen **Ausgabenschutz, der standardmäßig bei `$0.00` gesperrt bleibt, bis Sie ihn selbst freigeben**, automatische Tages-/Monatslimits und projektgenaue Kostenabrechnung. **100 % lokal (`127.0.0.1:8787`), null Abhängigkeiten (`0 pip` / `0 npm`), DSGVO-konform.**

### Schnellstart — Wählen Sie Ihren Modus

| Modus 1: Zero-Config IDE-Quota-Tracker | Modus 2: Projektgenauer Paid-API-Kostenschutz |
| :--- | :--- |
| **Ohne API-Keys und ohne Proxy-Setup.** Aus dem [**VS Code Marketplace**](https://marketplace.visualstudio.com/items?itemName=VladyslavVitko.ai-token-cost-tracker) oder [**Open VSX**](https://open-vsx.org/extension/VladyslavVitko/ai-token-cost-tracker) installieren → der eingebettete lokale Dienst liest automatisch alle 7 IDE- & KI-Chat-Quellen ein und zeigt kreisförmige Live-Quota-Ringe, während Paid APIs standardmäßig **Gesperrt** bleiben. | **Optional, für Freelancer, Agenturen & API-Power-User.** Provider-Keys lokal im `chmod 0600` Tresor hinterlegen → jedes Repo über `ai-api` oder `http://127.0.0.1:8787/p/<projekt>/v1` routen → Ausgabenschutz mit harten UTC-Budget-Limits freigeben und druckfertige **HTML/PDF-, CSV- & JSON-Kundenabrechnungen** exportieren. |

![AI Token and Cost Tracker 4-Schritte-Workflow: Zero-Config IDE-Kontingente, Virtuelle Projekt-Keys & Ausgabenschutz, Live USD/EUR & Prompt-Cache-Abrechnung sowie 1-Klick HTML/PDF-Kundenbericht](./docs/product-media/00-hero-workflow.svg)

| Paid API Cost Center (`USD $` / `EUR €`) | Inkludierte IDE-Abos & Live-Quota-Ringe (`$0.00`) | Modell-Katalog, 2×2 Charts & Kunden-Exporte |
| :---: | :---: | :---: |
| [![Paid API Cost Center](./docs/product-media/01-paid-api-cost-center-pro.png)](./docs/product-media/01-paid-api-cost-center-pro.png) | [![Inkludierte IDE-Abo-Analytik](./docs/product-media/02-ide-plan-analytics-and-isolation.png)](./docs/product-media/02-ide-plan-analytics-and-isolation.png) | [![Provider-Katalog & Diagramme](./docs/product-media/03-provider-registry-and-pro-license.png)](./docs/product-media/03-provider-registry-and-pro-license.png) |

### Kernfakten auf einen Blick

| Merkmal / Kategorie | Technische Spezifikation |
| :--- | :--- |
| **Betrieb & Datenschutz** | **100 % Local-First** (`127.0.0.1:8787`, SQLite WAL), null Cloud-Telemetrie, DSGVO-konform ([PRIVACY.md](./PRIVACY.md), [SECURITY.md](./SECURITY.md)) |
| **Laufzeit-Abhängigkeiten** | **Null** (`0 pip` / `0 npm`, ausschließlich Python `>= 3.10` Standard Library — kein Docker, keine Node-Runtime, keine externe DB) |
| **Erfasste IDE-Abos (`$0.00`)** | **7 fehlerisolierte lokale Quellen:** Antigravity IDE, Cursor, GitHub Copilot, Claude Code, OpenAI Codex, Cline/Roo/Kilo Code, Continue (inkl. automatischer Schema-Drift-Prüfung) |
| **Erfasste Paid APIs (`$` / `€`)** | **4 integriert** (Google Gemini, Anthropic Claude, OpenAI, OpenRouter) + **eigene Endpunkte** (DeepSeek, Mistral, xAI, Ollama, vLLM) über 3 stabile Standard-Protokolle |
| **Kostenschutz & Key-Tresor** | **Standardmäßig gesperrt (`HTTP 403`)**, automatische UTC-Tages-/Monatslimits für USD & Tokens (`HTTP 429`), `chmod 0600` `secrets.json`, virtuelle Projekt-Keys (`vkey`) |
| **Plattformen & Lizenz** | Windows 10/11 (nativ & WSL2), macOS, Linux · **Free Community Edition dauerhaft kostenlos** + Commercial Pro (`24,99 $/Jahr`, `4,99 $/Mo.`, `49,99 $` Lifetime) |

---

## Inhaltsverzeichnis

1. [Warum AI Token & Cost Tracker? (Dual-Ledger, Einsatzszenarien & Vergleich)](#1-warum-ai-token--cost-tracker-dual-ledger-architektur)
2. [60-Sekunden-Schnellstart & Installation (Windows, macOS, Linux, WSL2)](#2-60-sekunden-schnellstart--installation)
3. [Multi-IDE-Bedienung, Statusleiste & Schnellmenü](#3-multi-ide-bedienung-statusleiste--schnellmenue)
4. [Kontextsensitive IDE-Isolation (4 Betriebsmodi)](#4-kontextsensitive-ide-isolation-4-betriebsmodi)
5. [Zero-Trust-Kostenschutz & Key-Sicherheit (`chmod 0600`)](#5-zero-trust-kostenschutz--key-sicherheit)
6. [Multi-Provider LLM-Gateway & Modell-Tarifkatalog](#6-multi-provider-llm-gateway--modell-tarifkatalog)
7. [SDKs, KI-Plugins & CLI anbinden (`ai-api` & `tracker-cli`)](#7-sdks-ki-plugins--cli-anbinden-ai-api--tracker-cli)
8. [Lizenzmodell (Free Community vs. Pro / Team Edition)](#8-lizenzmodell-free-vs-pro--team-edition)
9. [Systemarchitektur, REST-API & SQLite-Schema](#9-systemarchitektur-rest-api--sqlite-schema)
10. [Fehlerbehebung, Entwickler-QA & Deinstallation](#10-fehlerbehebung-entwickler-qa--deinstallation)
11. [Häufig gestellte Fragen (FAQ)](#11-haeufig-gestellte-fragen-faq)

---

<a id="1-warum-ai-token--cost-tracker-dual-ledger-architektur"></a>
<a id="ueberblick--wertversprechen"></a>

## 1. Warum AI Token & Cost Tracker? (Dual-Ledger-Architektur)

Moderne KI-gestützte Softwareentwicklung kombiniert **pauschale IDE-Abonnements** (Antigravity Weekly Plan, Cursor Pro Monthly Plan, GitHub Copilot, Claude Code) mit **nutzungsbasierten API-Schlüsseln** (Google Gemini, Anthropic Claude, OpenAI, OpenRouter, DeepSeek). Ohne eine dedizierte lokale Kontrollschicht entstehen für Entwickler, Freelancer und Teams drei kritische Probleme:

1. **Nicht zuordenbare Kunden- & Projektkosten:** Monatsrechnungen der KI-Anbieter fassen alle Aufrufe zusammen und lassen sich keinem Kundenprojekt, Repository oder Workflow mehr zuordnen.
2. **Kostenfallen durch stillen Fallback:** Ist das inkludierte IDE-Kontingent erschöpft, schalten manche Tools unbemerkt auf hinterlegte API-Keys um und verursachen unerwartete Kosten.
3. **Verfälschte Metriken:** Das Vermischen von kostenfreien Abo-Tokens (`$0.00`) mit kostenpflichtigen API-Tokens verzerrt sowohl die Finanzbuchhaltung als auch die Prompt-Caching-Effizienz.

**AI Token & Cost Tracker v1.2.1** löst diese Probleme an der Wurzel durch einen gemeinsamen lokalen Daemon (`http://127.0.0.1:8787`) mit zwei strikt voneinander getrennten SQLite-WAL-Ledgern:

| Merkmal | Ledger 1: Inkludierter IDE-Abo-Plan (`panel-plan`) | Ledger 2: Paid Multi-Model API (`panel-paid`) |
| :--- | :--- | :--- |
| **Zusatzkosten** | **Immer `$0.00` / `€0.00`** (im IDE-Abonnement enthalten) | **Exakte Einzelabrechnung in `USD ($)` & `EUR (€)`** |
| **Datenquellen** | Lokale IDE- & KI-Extension-Transkripte über **7 Quellen** (`antigravity`, `cursor`, `copilot`, `claude-code`, `codex`, `cline`, `continue`), automatisch im Hintergrund selbstkalibrierende diskrete `7d`/`5h`-Live-Quota-Telemetrie (inkl. `Gemini Neon`, `Carbon`, `Helium`, `Hydrogen`, automatischer Mid-Cycle-Reset-Erkennung sowie gedrosselter offizieller `agy usage --json`-CLI-Abfrage), Hooks (`agy_plan_hook.py`, `cursor_plan_hook.py`, `claude_plan_hook.py`), verlustfreier Zero-Config Multi-Geräte-Sync (`globalState` mit 14-Tage-`cycle_summary`-Rollups + stiller `.ai-token-tracker`-Mesh) & Cursor Usage-CSV-Import | Lokaler Multi-Provider Tracking Reverse Proxy (`/p/<projekt>/...` und `/p/<projekt>/v1/...`) + automatischer Multi-Geräte-Sync |
| **IDE-Sichtbarkeit** | Native Plan-IDEs (**Antigravity**, **Cursor**) isolieren strikt auf den eigenen Plan & kreisförmige Live-Quota-Ringe (`Woche` / `5-Stunden` / `Monat` `%` frei + Reset-Countdown); **VS Code / VSCodium / Windsurf** zeigen aktive Host-Extensions; **Browser-Hub** zeigt **Alle aktiven KI-Pläne & Extensions (`all`)** | In **allen** IDEs (Antigravity, Cursor, VS Code, VSCodium, Windsurf) sowie im Standalone-Browser verfügbar |
| **Token-Metriken** | Live-IDE-Quota-Ringe (`%` verbleibend + Reset-Timer), `Uncached Input`, `Cache Read`, `Output`, `Cache-Hit-Quote (%)`, `Theoretischer API-Gegenwert ($)` | `Uncached Input`, `Cache Write (1.25×)`, `Cache Read`, `Output`, `Thinking / Reasoning`, `Netto-Cache-Ersparnis ($)` |
| **Kostenschutz** | Dynamische IDE-/Extension-Limits (automatisch aktuell auch nach IDE-Updates); löst bei erschöpftem Abo-Kontingent niemals kostenpflichtige API-Aufrufe aus | Standardmäßig **`GESPERRT`** + gold umrahmte UTC-Tages-/Monatslimits für **USD & Tokens** (`HTTP 429`) |

<a id="11-fuer-wen-wurde-ai-token--cost-tracker-entwickelt"></a>

### 1.1 Für wen wurde AI Token & Cost Tracker entwickelt? (4 Einsatzszenarien)

- **Solo-Entwickler & KI-Power-User:** Schützen Sie sich vor unerwarteten API-Rechnungen durch den standardmäßig `GESPERRTEN` Paid-API-Schutzschalter (`HTTP 403`), harte UTC-Tages-/Monatslimits für USD und Tokens (`HTTP 429`) sowie kreisförmige Live-Quota-Ringe Ihrer IDE-Abos.
- **Freelancer & Software-Agenturen:** Ordnen Sie jedes Kunden-Repository über einen projektspezifischen virtuellen Schlüssel (`vkey::<projekt>::<token>`) exakt zu und exportieren Sie druckfertige HTML/PDF-, UTF-8-BOM-CSV- oder JSON-Abrechnungen inkl. Aufschlag % und MwSt. %.
- **DSGVO- & sicherheitskritische EU-Teams:** Alle Prompts, Quellcodes, Projektnamen und `chmod 0600` API-Keys bleiben zu 100 % lokal auf Ihrer Hardware (`127.0.0.1:8787`) — ohne Cloud-Telemetrie, ohne `pip`/`npm`-Supply-Chain-Risiko und mit `SHA-256`-anonymisiertem Multi-Geräte-Sync.
- **Multi-IDE- & Multi-Workstation-Entwickler:** Überwachen Sie Antigravity IDE, Cursor, VS Code, VSCodium, Windsurf, GitHub Copilot, Claude Code, OpenAI Codex, Cline und Continue über einen gemeinsamen Daemon mit strikter nativer IDE-Isolation und automatischem Multi-PC-Sync.

<a id="12-objektiver-vergleich-mit-alternativen"></a>

### 1.2 Objektiver Vergleich mit Alternativen

| Funktion / Kriterium | AI Token & Cost Tracker | Passive Log-Tracker (`ccusage`, CodeBurn) | Cloud-LLM-Proxies (Helicone, Langfuse) | Self-Hosted Gateways (LiteLLM / Docker) |
| :--- | :--- | :--- | :--- | :--- |
| **100 % Local-First (Ohne Cloud-Telemetrie)** | **Ja (`127.0.0.1` SQLite WAL)** | Ja | Nein (Cloud-Erfassung) | Eigener Server nötig |
| **Aktiver Paid-API-Schutzschalter & Budget-Sperre** | **Ja (Standard `GESPERRT` 403 + UTC USD/Token 429)** | Nein (nur Log-Auslesung) | Alerts / Gateway-Tarif | Ja (erfordert DB/Redis) |
| **Dual-Ledger-Trennung (`$0` IDE-Abos vs. Paid API)** | **Ja (Strikte SQLite- & UI-Trennung)** | Teilweise (Schätzwerte) | Nur Paid API | Nur Paid API |
| **Native IDE-Statusleiste, Webview & Live-Quota-Ringe** | **Ja (VS Code, Cursor, Antigravity, Windsurf, VSCodium)** | CLI / externe App | Externes Web-Dashboard | Externe Admin-UI |
| **Laufzeit-Abhängigkeiten & Einrichtung** | **Null (Python `>= 3.10` stdlib, 1-Klick-VSIX)** | Node.js / npm / Binary | Cloud-Konto + API-Key | Python/Docker + Postgres |
| **Virtuelle Projekt-Keys (`vkey`) & `chmod 0600` Vault** | **Ja (echte Keys nie in Plugins sichtbar)** | Nicht zutreffend | Cloud-Virtual-Keys | Proxy-Master-/Virtual-Keys |
| **Prompt-Caching-Bilanz (`1.25×` Write & Netto-Ersparnis)** | **Ja (Gemini, Anthropic, OpenAI, OpenRouter)** | Je nach Adapter | Ja | Ja |
| **Kundenabrechnungs-Exporte (HTML/PDF Aufschlag/MwSt., CSV, JSON)** | **Ja (Pro / Team)** | Basis CSV/JSON | Enterprise / Pro | Eigene Auswertung |

---

<a id="2-60-sekunden-schnellstart--installation"></a>
<a id="voraussetzungen--installation"></a>

## 2. 60-Sekunden-Schnellstart & Installation

### Systemvoraussetzungen

- **Betriebssysteme:** **Windows 10/11** (nativ & WSL2), **macOS** (`launchd`) und **Linux** (`systemd --user`, Desktop sowie Remote-SSH).
- **Python-Laufzeitumgebung:** `python3 >= 3.10` mit **100 % Python Standard Library** (`0 pip`- und `0 npm`-Laufzeitpakete; keinerlei Abhängigkeit von virtuellen Environments, Docker oder DDEV).
- **Unterstützte IDEs:** VS Code (`^1.85.0`), Antigravity IDE, Cursor, Windsurf, VSCodium sowie CLI-/JetBrains-Anbindung über den lokalen Proxy und Browser-Hub.

### Option A: Zero-Config Extension-Installation (Empfohlen — 1 Klick)

Das Extension-Paket ist **zu 100 % autonom (self-contained)**: Es enthält sowohl das Webview-UI als auch das komplette Python-Backend (`extension/backend/`) und startet den gemeinsamen Hintergrund-Daemon (`127.0.0.1:8787`) automatisch beim IDE-Start.

1. **Aus der Registry installieren:**
   - **VS Code:** Direkt aus dem [**Visual Studio Marketplace (`VladyslavVitko.ai-token-cost-tracker`)**](https://marketplace.visualstudio.com/items?itemName=VladyslavVitko.ai-token-cost-tracker) installieren.
   - **Antigravity IDE, Cursor, Windsurf, VSCodium:** Direkt aus der [**Open VSX Registry (`VladyslavVitko/ai-token-cost-tracker`)**](https://open-vsx.org/extension/VladyslavVitko/ai-token-cost-tracker) installieren.
   - **Oder direkte `.vsix`-Offline-Installation:** Laden Sie [`ai-token-tracker-1.2.1.vsix`](https://github.com/Vladyslav-Vitko/ai-token-tracker/releases/latest) herunter und wählen Sie `Ctrl+Shift+P` (`Cmd+Shift+P` unter macOS) → **`Extensions: Install from VSIX...`**.
2. **Sofort loslegen:**
   - In der rechten unteren Statusleiste Ihrer IDE erscheint: `🛡️ Plan: ... | Paid API: GESPERRT ($0.00)`.
   - Klicken Sie auf das Statusleisten-Widget, um das **Schnellmenü** zu öffnen, das **Inkludierte Plan-Dashboard (`$0.00`)** oder **Paid-API-Dashboard (`$ / €`)** anzuzeigen, Provider-API-Keys (`chmod 0600`) zu hinterlegen oder den **Multi-IDE-Hub im Browser** (`http://127.0.0.1:8787`) zu starten.

### Option B: CLI- & Service-Installation aus lokalem Checkout (`./install.sh` — Linux, WSL2, macOS)

Wenn Sie einen lokalen Quellcode-Checkout nutzen und zusätzlich die CLI-Befehle (`ai-api`, `tracker-cli`) in `~/.local/bin` sowie einen Betriebssystem-Hintergrunddienst (`systemd --user` bzw. `launchd`) einrichten möchten:

```bash
# Baut & installiert das autonome .vsix in alle erkannten IDEs + richtet OS-Daemon & CLI-Symlinks ein
./install.sh

# Oder direkt aus der Marketplace/Open-VSX-Galerie installieren, um automatische Hintergrund-Updates aktiv zu halten
./install.sh --marketplace
```

Was `./install.sh` deterministisch und idempotent ausführt:
1. Speichert den Installationspfad in `~/.config/ai-token-tracker/install_path` und initialisiert `config/settings.json`, `config/secrets.json` (`chmod 0600`) sowie die SQLite-WAL-Datenbank `data/usage.sqlite3`.
2. Verlinkt `ai-api`, `agy-api`, `tracker-cli` und `ai-tracker-server` nach `~/.local/bin/`.
3. Registriert Fail-Open Lifecycle- & Quota-Hooks (`bin/agy_plan_hook.py`, `bin/cursor_plan_hook.py` und `bin/claude_plan_hook.py`) ausschließlich für tatsächlich auf dem System vorhandene Plan-IDEs/CLIs.
4. Aktiviert den Hintergrunddienst (`~/.config/systemd/user/ai-token-tracker.service` unter Linux/WSL2 bzw. `~/Library/LaunchAgents/local.ai-token-tracker.plist` unter macOS).
5. Paketiert `vscode-extension/ai-token-tracker-1.2.1.vsix` und installiert die Erweiterung in alle erkannten lokalen sowie Remote-/WSL-IDEs (`antigravity-ide`, `cursor`, `code`, `code-insiders`, `codium`, `windsurf`).

---

<a id="3-multi-ide-bedienung-statusleiste--schnellmenue"></a>
<a id="multi-ide-extension--command-palette"></a>

## 3. Multi-IDE-Bedienung, Statusleiste & Schnellmenü

Nach der Aktivierung zeigt die Erweiterung in der rechten unteren Statusleiste Ihrer IDE ein kontextsensitives Live-Widget:

- **Gesperrter Standardzustand:**
  - Plan-IDEs (Antigravity / Cursor / KI-Extensions): `🛡️ Plan: 17.5k | Paid API: GESPERRT ($0.00)`
  - Reine API-IDEs (ohne KI-Chat-Extensions): `🛡️ Paid API: GESPERRT ($0.00 / €0.00)`
- **Freigegebener Zustand (`ARMED` — mit Warnhintergrund hervorgehoben):**
  - `🔥 Plan: 17.5k | Paid API [AKTIV]: $3.05 / €2.81`

### Zweistufiges Schnellmenü & Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`)

Ein Klick auf das Statusleisten-Widget öffnet ein kategorisiertes **zweistufiges QuickPick-Steuerzentrum**:
- **Kopfzeilen-Schnellbuttons:** Ein-Klick-Aktionen für **Sync/Refresh**, **Sprachwechsel EN | DE** und **Extension-Einstellungen**.
- **Kontextabhängige Sofort-Aktionen:** Blendet automatisch **Jetzt neu laden, um neue Version zu aktivieren** ganz oben ein, sobald ein Galerie-Update im Hintergrund geladen wurde, oder zeigt **Wiederherstellungs-Aktionen**, falls der Daemon offline ist.
- **Ebene 2 — System, Diagnose & Service:** Wartungsmenü mit `Back`-Navigation, Transkript-Rescan, Log-Ansicht, Python-Interpreter-Auswahl sowie Neustart/Stopp des gemeinsamen Daemons.

| Command ID | Titel in der Command Palette | Funktion & Geltungsbereich |
| :--- | :--- | :--- |
| `aiTokenTracker.quickMenu` | **AI Token Tracker: Hauptmenü & Schnellsteuerung öffnen** | Öffnet das zweistufige Schnellmenü (Dashboards, Modell-Starter, Schutzschalter, API-Keys, Lizenz, Browser-Hub, Diagnose). |
| `aiTokenTracker.openPlanDashboard` | **AI Token Tracker: Inkludierten IDE-Plan öffnen ($0.00)** | Öffnet Tab 1 (`panel-plan`) im IDE-Webview *(sichtbar bei aktivem Plan oder erkannter KI-Extension via `aiTokenTracker.hasPlan`)*. |
| `aiTokenTracker.openPaidDashboard` | **AI Token Tracker: Paid API & Kosten-Dashboard öffnen ($ / €)** | Öffnet Tab 2 (`panel-paid` — Multi-Provider Kostenabrechnung & Modell-Katalog) im IDE-Webview. |
| `aiTokenTracker.openBrowserHub` | **AI Token Tracker: Multi-IDE-Hub im Browser öffnen** | Öffnet das zentrale Multi-IDE Web-Dashboard (`http://127.0.0.1:8787`) im Standardbrowser. |
| `aiTokenTracker.startPaidAgent` | **AI Token Tracker: Paid API — Modellsitzung für Projekt starten** | Interaktiver Modell-Starter: Tracked Terminal (`ai-api`) starten, Projekt-URL/Virtual-Key (`vkey`) kopieren oder Testkonsole öffnen. |
| `aiTokenTracker.togglePaidLock` | **AI Token Tracker: Paid API — Ausgabenschutz umschalten (Sperren / Freigeben)** | Schaltet den globalen Paid-API-Ausgabenschutz (`paid_api_armed`: `GESPERRT` ↔ `FREIGEGEBEN`) sofort um. |
| `aiTokenTracker.setApiKey` | **AI Token Tracker: Paid API — Provider-API-Key hinterlegen (chmod 0600)** | Speichert oder löscht Provider-API-Keys über ein maskiertes Passwort-Eingabefeld (`chmod 0600`). |
| `aiTokenTracker.manageLicense` | **AI Token Tracker: Lizenz & Pro-Edition verwalten** | Verwaltet Free-Kontingente sowie die Aktivierung von Pro-/Team-Lizenzschlüsseln (Polar.sh, Lemon Squeezy, Offline `AITT1-*`). |
| `aiTokenTracker.syncPlanTranscripts` | **AI Token Tracker: Lokale Transkripte neu einlesen** | Stößt einen sofortigen inkrementellen SQLite-Sync aller aktiven IDE- & KI-Extension-Logs an (`when: aiTokenTracker.hasPlan`). |
| `aiTokenTracker.selectPython` | **AI Token Tracker: Python 3 Interpreter auswählen** | Dateiauswahl-Dialog zum expliziten Festlegen einer Python `>= 3.10` ausführbaren Datei (aktualisiert `aiTokenTracker.pythonPath`). |
| `aiTokenTracker.showLogs` | **AI Token Tracker: Erweiterungs- & Daemon-Logs anzeigen** | Öffnet das dedizierte VS Code Output-Fenster (`View` → `Output` → `AI Token Tracker`) zur Live-Diagnose. |
| `aiTokenTracker.checkForUpdates` | **AI Token Tracker: Nach Updates suchen & neue Version laden** | Prüft die Extension-Galerie auf Updates, erkennt bereitstehende Pakete und bietet einen sofortigen Reload an. |
| `aiTokenTracker.restartService` | **AI Token Tracker: Hintergrund-Service neu starten (Gemeinsamer Daemon)** | Startet den gemeinsamen Detached-Daemon (`127.0.0.1:8787`) sauber neu (`systemd --user` oder Hintergrundprozess). |
| `aiTokenTracker.stopService` | **AI Token Tracker: Hintergrund-Service beenden (Gemeinsamer Daemon)** | Beendet den gemeinsamen Daemon geordnet über alle offenen IDEs hinweg (mit Bestätigungsdialog bei aktiven Client-Leases). |

> **Gemeinsamer Multi-IDE Daemon & SemVer-Upgrade-Handshake:** Mehrere gleichzeitig geöffnete IDEs teilen sich einen einzigen Detached-Daemon (`127.0.0.1:8787`, Client-Leases unter `data/clients/`, rotierte Logs in `data/daemon.log`). Das Schließen eines IDE-Fensters trennt niemals andere laufende IDEs. Nach einem Extension-Update führt die Erweiterung automatisch einen SemVer-Upgrade-Handshake mit dem laufenden Daemon durch und lädt geöffnete Webviews/Browser-Tabs unter vollständigem Erhalt Ihrer SQLite-Historie neu.

### Extension-Einstellungen (`settings.json` der IDE)

| Einstellung | Typ | Standardwert | Beschreibung |
| :--- | :--- | :--- | :--- |
| `aiTokenTracker.pythonPath` | `string` | `""` | Optionaler expliziter Pfad zum Python 3 (`>= 3.10`) Interpreter (z. B. `C:\Python312\python.exe` oder `/usr/bin/python3`). Automatische Erkennung wenn leer. |
| `aiTokenTracker.servicePath` | `string` | `""` | Optionaler expliziter Pfad zu einer lokalen `ai-token-tracker`-Installation (nutzt automatisch das eingebettete VSIX-Backend oder `~/.config/ai-token-tracker/install_path` wenn leer). |
| `aiTokenTracker.apiHost` | `string` | `"127.0.0.1"` | Lokale Bind-Adresse des AI Token Tracker Daemons. |
| `aiTokenTracker.apiPort` | `number` | `8787` | Lokaler TCP-Port des AI Token Tracker Daemons. |
| `aiTokenTracker.language` | `string` | `"en"` | Oberflächensprache der Extension und des Dashboards (`"en"` = Englisch Standard, `"de"` = Deutsch). |
| `aiTokenTracker.updateNotifications` | `boolean` | `true` | Benachrichtigungen anzeigen, sobald eine neue Version von AI Token & Cost Tracker zum Neuladen bereitsteht oder aktualisiert wurde. |

---

<a id="4-kontextsensitive-ide-isolation-4-betriebsmodi"></a>
<a id="strikte-ide-kontext-isolation-4-betriebsmodi"></a>

## 4. Kontextsensitive IDE-Isolation (4 Betriebsmodi)

Sowohl die IDE-Statusleiste als auch das Dashboard passen sich automatisch an die jeweilige Host-Umgebung an und erzwingen eine strikte Mandantentrennung, sodass native Plan-IDEs niemals fremde IDE-Daten anzeigen:

### Modus 1: Antigravity IDE (`ide=antigravity`)
- **Tab 1 — Inkludierter Wochen-Plan (`$0.00`):** Wertet lokale Antigravity-Konversationen (`~/.gemini/antigravity/brain/`, `~/.gemini/antigravity-ide/brain/`, `~/.gemini/antigravity-cli/brain/`, inkl. `CHECKPOINT`-Kompaktierungsschritten mit exakten Token-Zählern, Step-Fallbacks und `.pb`-Metadaten), offizielle **`agy usage --json`**-Live-Server-Kontingente (exakte `%` über alle Geräte und WSL-Distributionen hinweg, automatische Erkennung über `~/.gemini/bin/agy`, `PATH` sowie Windows-/WSL-Pfade bei installierter und per `agy login` oder Command-Palette-Befehl **`AI Token Tracker: Bei Antigravity CLI anmelden`** angemeldeter Antigravity CLI `v1.5.22+`, fail-open mit adaptivem Backoff und sofortigem Post-Login-Sync) sowie den automatisch registrierten Fail-Open Lifecycle-Hook (`bin/agy_plan_hook.py`) aus. Sämtliche Kontingent-Kalibrierungen, Per-Pool-Idle-Ehrlichkeit (`—`, wenn ein Modell-Pool im aktiven Zyklus noch keine lokalen oder synchronisierten Sitzungen hat), Mid-Cycle-Reset-Erkennungen nach IDE-Updates sowie die verlustfreie 14-Tage-`cycle_summary`-Multi-Geräte-Synchronisation laufen 100 % automatisch im Hintergrund für **Gemini-Modelle (`Neon`, `Carbon`, `Helium`, `Hydrogen`, `Argon`, `Flash`)** sowie **Claude- & GPT-Modelle (`Fable`, `Opus`, `Sonnet`, `Haiku`, `GPT-6 Astra/Sol/Terra/Luna`)**; ohne angemeldete `agy` CLI werden lokale Transkript-Schätzungen dezent mit `~%`-Präfix und Hover-Details angezeigt.
- **Tab 2 — Kostenpflichtige Multi-Provider-API (`$` / `€`):** Vollständige Multi-Provider-Kostenabrechnung, Budget-Schutz und Modell-Katalog.

### Modus 2: Cursor IDE (`ide=cursor`)
- **Tab 1 — Monatlicher Guthaben-Pool (`$0.00` inklusive) & In-IDE On-Demand-Zusatzverbrauch (`$` / `€`):** Bildet das monatliche Cursor-Guthaben-Modell (`Pro $20/Monat`, `Teams $20/Monat`, `Pro+ $70/Monat`, `Ultra $400/Monat`, `Hobby $0`, inkl. unbegrenztem `Auto`-/`Tab`-Routing) chronologisch über den Abrechnungszyklus (`month_cycle`, `cursor_monthly_reset_day` konfigurierbar) ab:
  - **Zero-Config automatische Tarif-Erkennung (`cursor_plan_tier: "auto"`):** Erkennt die Cursor-Tarifstufe automatisch aus sanktionierten, nicht-geheimen Metadaten (`cursorAuth/stripeMembershipType` im schreibgeschützten `state.vscdb` — **ohne jemals JWTs oder Session-Tokens zu lesen**) sowie aus Cursor Usage-CSV-Exporten, optional überschreibbar in den Einstellungen.
  - **Klare Trennung Zone A vs. Zone B in Tab 1:** Trennt eindeutig zwischen Tokens im monatlichen Inklusiv-Guthaben (**Zone A · `$0.00`**) und nutzungsbasiertem **On-Demand-Zusatzverbrauch** oberhalb des Limits (**Zone B · `+$ / +€`**) im kreisförmigen Guthaben-Ring, den KPI-Karten, dem **Abrechnungszonen**-Filter (`Alle` / `Inklusive` / `Über Limit`), der Tagesdiagramm-Ansicht **Inklusive vs. Zusatz**, den sortierbaren Projekt-/Modell-/Sitzungstabellen sowie der IDE-Statusleiste — während Tab 2 (`Paid API`) strikt externen API-Keys über den lokalen Proxy vorbehalten bleibt.
  - **Drei sanktionierte Clean-Code-Datenquellen (Ohne Secret-/JWT-Scraping):**
    1. Offizieller Cursor Lifecycle-Hook (`~/.cursor/hooks.json` → `stop` → `bin/cursor_plan_hook.py`).
    2. Lokale Cursor Agent-Transkripte (`~/.cursor/projects/*/agent-transcripts/*.{jsonl,txt,json}`) mit automatischer Workspace-Projektzuordnung und Cache-Write-Erfassung.
    3. Idempotenter **Cursor Dashboard Usage-CSV-Import** (modernes 11-Spalten- sowie 7-Spalten-Format über Dashboard-Dialog oder `tracker-cli import-cursor-csv`), der Zeilen per SHA-256 dedupliziert, sowohl `Included`- als auch `On-Demand`-/`Usage-Based`-Zeilen sauber den jeweiligen Tab-1-Zonen zuordnet und externe `API Key` (BYOK)- sowie `Errored / No Charge`-Zeilen überspringt.
  - **Pro Edition On-Demand-Abrechnungsberichte:** Sobald On-Demand-Zusatzverbrauch anfällt (`> $0.00`), schalten Pro HTML-/PDF-Audit-Berichte (`plan.html`) automatisch interaktive **Aufschlag (%)**- & **MwSt. (%)**-Felder sowie **Inklusive- vs. Zusatz-Aufstellungen** pro Projekt, Modell und Tag frei (ebenso in `plan.csv` & `plan.json`).
- **Strikte Isolation:** Cursor zeigt niemals Antigravity-Daten an und Antigravity niemals Cursor-Daten.

### Modus 3: VS Code, VSCodium, Windsurf & Multi-Extension-IDEs (`vscode`, `vscodium`, `windsurf`, `jetbrains`)
- **Automatische Erkennung installierter KI-Chat-Extensions (inkl. benutzerdefinierter VS Code Profile & WSL/Windows-Pfadbrücke):**
  - Erkennt automatisch installierte KI-Chat-Extensions und lokale Sitzungsprotokolle über Standard- und benutzerdefinierte VS Code Profile (`User/profiles/*`) hinweg für:
    - **Google Antigravity** (`google.google-antigravity`)
    - **GitHub Copilot Chat** (`github.copilot-chat` — Delta-Streams, Editing-Sessions & schreibgeschützter Session-Fallback)
    - **Anthropic Claude Code** (`anthropic.claude-code` / `~/.claude/projects`)
    - **OpenAI Codex / ChatGPT** (`openai.chatgpt` / `~/.codex/sessions`)
    - **Cline / Roo Code / Kilo Code** (`saoudrizwan.claude-dev`, `rooveterinaryinc.roo-cline`, `kilocode.kilo-code`)
    - **Continue.dev** (`continue.continue` / `~/.continue/sessions`)
  - Sobald mindestens eine KI-Chat-Extension aktiv ist, wird **Tab 1 (`panel-plan`) automatisch freigeschaltet** — inklusive Quellen-Umschalter zwischen **Alle aktiven KI-Pläne & Extensions (`all`)** und jeder einzelnen Extension.
- **Reiner API-Modus:** Ist keine KI-Chat-Extension in der Host-IDE installiert, bleibt Tab 1 ausgeblendet (`has_plan: false`) und das Dashboard öffnet direkt **Tab 2 (Kostenpflichtige Multi-Provider-API)**.

### Modus 4: Standalone Web-Browser-Hub (`http://127.0.0.1:8787`, `ide=browser`)
- Dient als **zentraler Multi-IDE-Leitstand (`surface=all`)** über alle 7 IDE- und Extension-Quellen Ihres Systems hinweg.
- Zeigt interaktive **Quellen-Karten aktiver IDEs & KI-Extensions** mit ihrem jeweiligen nativen Abrechnungszyklus (`Wöchentlich` vs. `Monatlich`), einen expliziten Hinweis bei **Gemischten Abrechnungszyklen** sowie einen Chart-Umschalter (**`Nach Modell` / `Nach IDE / Quelle`**).
- **30-Sekunden-Hintergrund-Sync:** Indiziert Transkripte aller 7 Adapter fortlaufend im Hintergrund — sodass auch eine zweite IDE ohne installiertes Plugin lückenlos in SQLite WAL erfasst wird, ohne die native IDE-Isolation zu durchbrechen.

---

<a id="5-zero-trust-kostenschutz--key-sicherheit"></a>
<a id="sicherheitsarchitektur--zero-trust-garantien"></a>

## 5. Zero-Trust-Kostenschutz & Key-Sicherheit (`chmod 0600`)

> [!IMPORTANT]
> **Kein automatischer Wechsel auf kostenpflichtige APIs:** Wenn das Wochen- oder Monats-Kontingent einer IDE erschöpft ist, schaltet AI Token & Cost Tracker **niemals** automatisch auf kostenpflichtige API-Keys um.

1. **Hardware-artiger Ausgaben-Schutzschalter (`paid_api_armed: false` als Standard):**
   - Im Standardzustand **`PAID API: GESPERRT`** lehnt der lokale Proxy jeden kostenpflichtigen Request sofort mit `HTTP 403 PERMISSION_DENIED` ab.
   - Kostenpflichtige API-Aufrufe werden nur weitergeleitet, wenn Sie den Schutzschalter explizit über die Statusleiste, das Dashboard oder `tracker-cli arm` auf **`FREIGEGEBEN (ARMED)`** schalten.
2. **Harte UTC-Tages- und Monats-Limits für Kosten & Tokens (`block_on_budget_exceeded: true`):**
   - Konfigurierbar in einem klar durch einen **goldenen Rahmen** gekennzeichneten Bereich für die **Externe Paid API**, eindeutig getrennt von den kostenfreien `$0.00` IDE-Abos.
   - Vor jedem ausgehenden Request prüft der Proxy die aufgelaufene UTC-Tages- und Monatsnutzung gegen `daily_budget_limit_usd` (Standard `$15.00`), `monthly_budget_limit_usd` (Standard `$120.00`) sowie optionale `daily_token_limit`- / `monthly_token_limit`-Obergrenzen.
   - Beim Erreichen eines aktiven Limits wird der kostenpflichtige Aufruf sofort mit `HTTP 429 RESOURCE_EXHAUSTED` blockiert.
3. **`chmod 0600` Key-Tresor & Virtuelle Projekt-Keys (`vkey`):**
   - Ihre echten Provider-API-Schlüssel werden ausschließlich lokal in `config/secrets.json` mit erzwungenen POSIX-Dateirechten `0600` (nur Eigentümer-Zugriff) gespeichert.
   - IDE-Plugins, CLI-Skripte und Subshells erhalten niemals Ihre echten API-Keys, sondern authentifizieren sich mit einem projektgebundenen **Virtuellen Projekt-Key**: `vkey::<projektname>::<local_proxy_token>`.
   - Der lokale Proxy prüft das Token zeitkonstant (`hmac.compare_digest`), ordnet den Aufruf `<projektname>` zu und injiziert den echten Provider-Key erst für die ausgehende HTTPS-Verbindung.
4. **100 % Lokale Datensouveränität (DSGVO / GDPR) & Web-Härtung:**
   - Keinerlei Cloud-Telemetrie: Prompts, Antworten, Projektnamen und API-Schlüssel verlassen niemals Ihr Gerät (siehe [PRIVACY.md](./PRIVACY.md)).
   - Geschützt durch strikte `Content-Security-Policy` (Nonce-basiert im Webview, `default-src 'self'` im Browser), `X-Content-Type-Options: nosniff`, Regex-Eingabevalidierung und Path-Traversal-Schutz.

---

<a id="6-multi-provider-llm-gateway--modell-tarifkatalog"></a>
<a id="multi-provider-llm-gateway--tarif-engine"></a>

## 6. Multi-Provider LLM-Gateway & Modell-Tarifkatalog

Der lokale Reverse Proxy (`tracker/proxy_handler.py`) verarbeitet sowohl synchrone JSON-Antworten als auch **Echtzeit-SSE-Streaming (`text/event-stream`)** über alle großen LLM-Protokolle hinweg:

### Unterstützte Protokolle & Abrechnungsfunktionen

- **Google Gemini Native (`/v1beta/models/...`) & OpenAI-Compat (`/v1/chat/completions`):**
  - Automatische Pfad-Normalisierung von `/p/<projekt>/gemini/v1/chat/completions` auf `/v1beta/openai/chat/completions`.
  - Exakte Erfassung von `promptTokenCount`, `cachedContentTokenCount`, `cacheCreationTokenCount`, `candidatesTokenCount` sowie **`thoughtsTokenCount`** (Thinking-/Reasoning-Tokens) inkl. `1.25×` Cache-Write-Kalkulation für Gemini 4.
  - Unterstützt **datumsabhängige Tarifregeln (`effective_from` / `effective_until`)** für automatische Wechsel zwischen Intro- und Standard-Tarifen (z. B. `gemini-3.8-flash` ab 01.01.2027 von `$0.75/$3.75` auf `$1.50/$7.50`).
- **Anthropic Messages API (`/v1/messages`):**
  - Zustandsbehafteter **Split-Event-SSE-Akkumulator**: kombiniert `input_tokens`, `cache_creation_input_tokens` (**Cache Write**) und `cache_read_input_tokens` (**Cache Read**) aus `message_start` mit den kumulativen `output_tokens` aus `message_delta`.
  - Exakte Prompt-Caching-Kalkulation inkl. Cache-Write-Aufschlag (`1.25×` bei 5m TTL), Cache-Read-Rabatt (`0.10×`) und Ausweis der **Netto-Cache-Ersparnis** (`read_discount - write_surcharge`).
- **OpenAI & OpenRouter (`/v1/chat/completions` & `/v1/responses`):**
  - Injiziert bei Streaming-Requests (`stream: true`) automatisch `"stream_options": {"include_usage": true}`, damit im letzten SSE-Chunk exakte Token-Zähler geliefert werden.
  - Erfasst gecachte Input-Tokens, Cache-Write-Tokens sowie Reasoning-Tokens (`completion_tokens_details.reasoning_tokens` / `output_tokens_details`).
- **Eigene Provider (Lokal & Cloud):**
  - Beliebige OpenAI-, Anthropic- oder Gemini-kompatible Endpunkte (z. B. **DeepSeek**, **Mistral**, **xAI / Grok**, **Groq**, **Ollama**, **vLLM**, **LM Studio**) lassen sich im Dashboard, per CLI oder REST-API registrieren.

### Editierbare Modell-Tarifregeln & DSGVO-konformer Opt-In Katalog-Sync

Alle Modelltarife basieren auf **flexiblen Wildcard-Mustern** (`claude-*sonnet*`, `gpt-6*`, `deepseek/deepseek-v4*flash*`, `*`), unterstützen **datumsabhängige Tarifwechsel** (`effective_from` / `effective_until`) und lassen sich mit **1 Klick** im Dashboard (**Tab 2 → Modell-Katalog**) oder per `tracker-cli list-models` / `tracker-cli add-model` anpassen (maschinenlesbares JSON-Manifest unter [`docs/catalog/v1/models.json`](./docs/catalog/v1/models.json) sowie in [`llms-full.txt`](./llms-full.txt)).

- **DSGVO-sauberer Opt-In Katalog-Sync (standardmäßig `auto_update: false`):** Über **↻ Katalog prüfen** auf Tab 2, per `tracker-cli sync-catalog` oder optional wöchentlich unter **Einstellungen → Diagnose & Daten** lässt sich die SHA-256-verifizierte statische `models.json` per Zero-PII HTTPS-`GET` abrufen (ohne Telemetrie, Cookies, API-Keys oder Nutzungsdaten). Eigene Tarifanpassungen und Custom-Modelle werden **niemals** überschrieben; Enterprise-Teams können über `catalog_sync.source_url` eine interne Intranet-URL hinterlegen.

<details>
<summary><strong>Integrierten Basis-Tarifkatalog anzeigen (Im UI &amp; per CLI editierbar · Stand: 23.12.2026)</strong></summary>

> *Hinweis: Provider-Listenpreise ändern sich regelmäßig. Die folgende Tabelle bildet den verifizierten Stand vom 23.12.2026 ab — Tarife lassen sich jederzeit per **↻ Katalog prüfen** / `tracker-cli sync-catalog` oder lokal im UI aktualisieren, ohne auf ein Extension-Update warten zu müssen. Bestandsaufrufe an `gemini-4-argon` werden automatisch zu `gemini-4-carbon`-Konditionen berechnet.*

| Provider | Modell-Pattern | Bezeichnung | Input / 1M | Cache Write / 1M | Cache Read / 1M | Output / 1M | Thinking / 1M | Gültigkeit |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| `gemini` | `gemini-4-carbon*` | Gemini 4 Carbon | `$4.00` | `$5.00` | `$0.20` | `$20.00` | `$20.00` | Immer |
| `gemini` | `gemini-4-neon*` | Gemini 4 Neon *(Standard)* | `$3.00` | `$3.75` | `$0.15` | `$15.00` | `$15.00` | Immer |
| `gemini` | `gemini*helium*` | Gemini Helium | `$1.50` | `$1.875` | `$0.075` | `$7.50` | `$7.50` | Immer |
| `gemini` | `gemini-4-hydrogen*` | Gemini 4 Hydrogen | `$1.50` | `$1.875` | `$0.075` | `$7.50` | `$7.50` | Immer |
| `gemini` | `gemini-3*flash*` | Gemini 3.8 Flash (Intro) | `$0.75` | `$0.00` | `$0.075` | `$3.75` | `$3.75` | `2026-01-01` – `2026-12-31` |
| `gemini` | `gemini-3*flash*` | Gemini 3.8 Flash (Standard) | `$1.50` | `$0.00` | `$0.15` | `$7.50` | `$7.50` | ab `2027-01-01` |
| `gemini` | `gemini-3*flash-lite*` | Gemini 3.5 Flash-Lite | `$0.30` | `$0.00` | `$0.03` | `$2.50` | `$2.50` | Immer |
| `anthropic` | `claude-*fable*` | Claude Fable 5.2 | `$8.00` | `$10.00` | `$0.20` | `$40.00` | `$40.00` | Immer |
| `anthropic` | `claude-*opus*` | Claude Opus 5.6 | `$4.00` | `$5.00` | `$0.20` | `$20.00` | `$20.00` | Immer |
| `anthropic` | `claude-*sonnet*` | Claude Sonnet 5.6 | `$2.00` | `$2.50` | `$0.10` | `$10.00` | `$10.00` | Immer |
| `anthropic` | `claude-*haiku*` | Claude Haiku 5.5 | `$0.10` | `$0.125` | `$0.01` | `$0.50` | `$0.50` | Immer |
| `openai` | `gpt-6*astra*` | OpenAI GPT-6.3 Astra | `$8.00` | `$10.00` | `$0.40` | `$40.00` | `$40.00` | Immer |
| `openai` | `gpt-6*sol*` | OpenAI GPT-6.2 Sol | `$2.00` | `$2.50` | `$0.10` | `$10.00` | `$10.00` | Immer |
| `openai` | `gpt-6*terra*` | OpenAI GPT-6.1 Terra | `$1.00` | `$1.25` | `$0.05` | `$5.00` | `$5.00` | Immer |
| `openai` | `gpt-6*luna*` | OpenAI GPT-6 Luna | `$0.10` | `$0.125` | `$0.01` | `$0.50` | `$0.50` | Immer |
| `openai` | `gpt-5*` | OpenAI GPT-5.4 (Bestandsmodell) | `$2.50` | `$0.00` | `$0.25` | `$15.00` | `$15.00` | Immer |
| `openrouter` | `deepseek/deepseek-v4*` | DeepSeek V4 Pro | `$0.66` | `$0.00` | `$0.10` | `$1.98` | `$1.98` | Immer |
| `openrouter` | `deepseek/deepseek-v4*flash*` | DeepSeek V4.1 Flash | `$0.05` | `$0.00` | `$0.01` | `$0.45` | `$0.45` | Immer |
| `openrouter` | `x-ai/grok-4*` | xAI Grok 4.7 | `$2.00` | `$0.00` | `$0.50` | `$6.00` | `$6.00` | Immer |
| `openrouter` | `qwen/qwen4-max*` | Qwen4 Max | `$1.43` | `$0.00` | `$0.071` | `$4.28` | `$4.28` | Immer |
| `openrouter` | `mistralai/mistral-large*` | Mistral Large 3 | `$0.50` | `$0.00` | `$0.05` | `$1.50` | `$1.50` | Immer |
| `*` | `*` | Fallback Standard-Tarif | `$2.00` | `$0.00` | `$0.20` | `$10.00` | `$10.00` | Fallback |

</details>

---

<a id="7-sdks-ki-plugins--cli-anbinden-ai-api--tracker-cli"></a>
<a id="lokale-proxy-endpunkte--sdk-plugin-integration"></a>
<a id="cli-referenz-tracker-cli--ai-api"></a>

## 7. SDKs, KI-Plugins & CLI anbinden (`ai-api` & `tracker-cli`)

Externe IDE-Erweiterungen (**Continue, Cline, Roo Code, Kilo Code, JetBrains AI, Zed, Aider**) und eigene Applikationen lassen sich direkt über die lokalen Projekt-Endpunkte anbinden. Kopieren Sie Ihren **Virtuellen Projekt-Key** (`vkey::<projektname>::<token>`) mit einem Klick im Dashboard unter **Endpunkte & Keys**, über `ai-api --print-env` oder per `GET /api/ide-connection?project=<projektname>`.

### 7.1 Lokale Routing-URL-Matrix

| Protokoll / Einsatzbereich | Lokale Base-URL (pro Projekt) | Authentifizierungs-Header |
| :--- | :--- | :--- |
| **Unified OpenAI-Compatible** *(Auto-Routing nach Modellname)* | `http://127.0.0.1:8787/p/<projektname>/v1` | `Authorization: Bearer vkey::<projektname>::<token>` |
| **Provider-spezifisch OpenAI-Compat** *(OpenAI, OpenRouter, DeepSeek, Custom)* | `http://127.0.0.1:8787/p/<projektname>/<provider>/v1` | `Authorization: Bearer vkey::<projektname>::<token>` |
| **Anthropic Messages API** (`/v1/messages`) | `http://127.0.0.1:8787/p/<projektname>/anthropic` | `x-api-key: vkey::<projektname>::<token>` |
| **Google Gemini Native API** (`/v1beta/models/...`) | `http://127.0.0.1:8787/p/<projektname>/gemini` *(oder `/p/<projektname>`)* | `X-Goog-Api-Key: vkey::<projektname>::<token>` |

> **Alternative Header-Steuerung:** Clients mit festen Basis-URLs (`http://127.0.0.1:8787/v1/...`) können Projekt und Provider auch per HTTP-Header `X-Project-Name: <projektname>` und `X-Provider: <provider_id>` übergeben.

### 7.2 Konfigurationsbeispiele für Plugins & SDKs

#### Continue / Cline / Roo Code (`config.json`)

```json
{
  "models": [
    {
      "title": "Claude Sonnet 5.6 (Tracked via AI Token Tracker)",
      "provider": "openai",
      "model": "claude-sonnet-5-6",
      "apiBase": "http://127.0.0.1:8787/p/my-project/v1",
      "apiKey": "vkey::my-project::<IHR-LOKALER-PROXY-TOKEN>"
    }
  ]
}
```

#### Python OpenAI SDK (Auto-Routing für beliebige Provider)

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:8787/p/erp-portal/v1",
    api_key="vkey::erp-portal::<IHR-LOKALER-PROXY-TOKEN>",
)

response = client.chat.completions.create(
    model="gemini-4-neon",
    messages=[{"role": "user", "content": "Führe ein Sicherheits-Audit des Datenbankschemas durch."}],
    stream=True,
)
for chunk in response:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="")
```

### 7.3 `ai-api` (bzw. Alias `agy-api`) — Projektgebundener Paid-API-Starter

`ai-api` erkennt automatisch das aktuelle Arbeitsverzeichnis als Projektname (oder akzeptiert `--project <name>`), injiziert `vkey::<projekt>::<token>` sowie die lokalen Proxy-URLs (`GOOGLE_GEMINI_BASE_URL`, `ANTHROPIC_BASE_URL`, `OPENAI_BASE_URL`) und startet getrackte CLI-Sitzungen (auch direkt aus der IDE startbar über **`AI Token Tracker: Paid API — Modellsitzung für Projekt starten`**):

```bash
# 1. Google Gemini Paid-API-Sitzung starten (startet 'agy' CLI oder Tracked Shell; --auto-arm gibt Proxy frei)
ai-api --model gemini-4-neon --effort high --auto-arm

# 2. Anthropic Claude Paid-API-Sitzung starten (startet 'claude' CLI oder Tracked Shell mit ANTHROPIC_BASE_URL)
ai-api --provider anthropic --model claude-sonnet-5-6

# 3. Beliebiges Skript oder Kommando im getrackten Projektkontext ausführen (--exec oder --)
ai-api --project shop2022 --provider openai --model gpt-6.2-sol -- python3 scripts/migrate.py

# 4. Shell-Export-Variablen für das aktuelle Projekt und den gewählten Provider ausgeben
eval "$(ai-api --project cms --provider anthropic --model claude-sonnet-5-6 --print-env)"
```

### 7.4 `tracker-cli` — Terminal-Verwaltung, Katalog & Berichte

```bash
# Gesamtstatus prüfen (Schutzschalter, hinterlegte Provider-Keys, Tages-/Monatsausgaben, erkannte Plan-IDEs)
tracker-cli status

# Paid-API-Schutzschalter explizit freigeben (ARM) oder sperren (LOCK)
tracker-cli arm
tracker-cli lock

# Provider-API-Schlüssel sicher in config/secrets.json (chmod 0600) speichern
tracker-cli set-key --provider gemini
tracker-cli set-key --provider anthropic
tracker-cli set-key --provider openai
tracker-cli set-key --provider openrouter

# Eigenen OpenAI-/Anthropic-/Gemini-kompatiblen Provider registrieren (z. B. DeepSeek, Mistral, Ollama)
tracker-cli add-provider \
  --id deepseek \
  --label "DeepSeek API" \
  --protocol openai \
  --base-url https://api.deepseek.com \
  --key sk-deepseek-...

# Alle registrierten Modelle & Tarifregeln auflisten (optional nach Provider gefiltert)
tracker-cli list-models
tracker-cli list-models --provider anthropic

# DSGVO-sauberer Opt-In-Abgleich des verifizierten statischen Modell-Preiskatalogs (überschreibt nie eigene Anpassungen)
tracker-cli sync-catalog --check
tracker-cli sync-catalog
tracker-cli sync-catalog --reset

# Modell-Tarifregel hinzufügen oder aktualisieren (Preise pro 1M Tokens in USD)
tracker-cli add-model \
  --provider deepseek \
  --pattern "deepseek-reasoner*" \
  --label "DeepSeek R1 Reasoner" \
  --input 0.55 \
  --cache-write 0.00 \
  --cached-input 0.14 \
  --output 2.19 \
  --thinking 2.19

# Lokale IDE-Abo-Transkripte synchronisieren oder Cursor Usage-CSV importieren
tracker-cli sync --ide all
tracker-cli import-cursor-csv ~/Downloads/cursor-usage.csv --project cms

# Strikt getrennte Terminal-Reports ausgeben oder als HTML/PDF, CSV & JSON exportieren (Pro/Team)
tracker-cli report --ledger plan --ide antigravity --period week
tracker-cli report --ledger plan --ide cursor --period month_cycle
tracker-cli report --ledger paid --period month --provider all
tracker-cli export --ledger paid --format html --period month --markup 15 --vat 19 --client "Muster GmbH" -o paid_report.html

# Lizenzstatus prüfen, online aktualisieren sowie Pro-/Team-Lizenzschlüssel aktivieren oder deaktivieren
tracker-cli license
tracker-cli license --refresh
tracker-cli activate AITT1-PRO-PERPETUAL-...
tracker-cli deactivate
```

---

<a id="8-lizenzmodell-free-vs-pro--team-edition"></a>
<a id="lizenzmodell-free-vs-pro--team-edition"></a>

## 8. Lizenzmodell (Free Community vs. Pro / Team Edition)

AI Token & Cost Tracker wird unter einer **Dual-Tier Freemium- & Kommerziellen Nutzungslizenz** bereitgestellt (siehe [LICENSE.md](./LICENSE.md) und [PRIVACY.md](./PRIVACY.md)). Sämtliche Sicherheitsfunktionen (`LOCKED` / `ARMED`, Budget-Schutzschalter) sowie die gesamte `$0.00` IDE-Abo-Plan-Analytik sind **dauerhaft zu 100 % kostenlos**.

### Praxis-ROI für Pro: Vorher vs. Nachher an 1 Kundenprojekt

| Aspekt | Vorher (Rohe Provider-Rechnungen) | Nachher (Mit Commercial Pro) |
| :--- | :--- | :--- |
| **Kostentransparenz** | Eine gemischte `$142.80` Monatsrechnung über Anthropic, Gemini & OpenAI aus 4 Repos | Eigener `vkey::acme-erp::...` weist exakt **`$64.20`** API-Kosten + **`$38.40`** Prompt-Cache-Ersparnis nach |
| **Kundenabrechnung & Buchhaltung** | ~45 Min. manuelle Excel-Zuordnung oder KI-Kosten aus eigener Marge getragen | 1-Klick **Export → Kundenbericht (HTML / PDF)** (`--markup 15 --vat 19 --client "Muster GmbH"`) → **`$87.86` (`€80.83`)** druckfertige Rechnungsanlage inkl. **`SHA-256` Prüfsumme** |
| **Amortisation** | Monatlicher Margenverlust durch nicht weiterberechnete Tokens | **Eine einzige Kundenrechnung refinanziert Jährlich Pro (`24,99 $/Jahr`) um das 3,5-Fache** |

Die **Commercial Pro & Team Editionen** richten sich an Freelancer, Agenturen und Entwicklerteams, die KI-Kosten projektgenau weiterberechnen, viele Kunden-Repositories betreuen oder revisionssichere `CSV`- / `JSON`- / `HTML-PDF`-Exporte für Buchhaltung und Steuerberatung benötigen:

| Funktion / Leistungsumfang | Free Community Edition (`FREE`) | Commercial Pro / Team Edition (`PRO` / `TEAM`) |
| :--- | :--- | :--- |
| **Inkludierte IDE-Abo-Plan-Analytik (`$0.00`)** | **Unbegrenzt** (Alle 7 Plan-IDEs & Extensions) | **Unbegrenzt** (Alle 7 Plan-IDEs & Extensions) |
| **Multi-Geräte-Sync über 2+ Rechner (`Abo` & `Paid API`)** | **Enthalten (`$0.00` · Zero-Config · Standard-SHA-256)** | **Enthalten** |
| **Paid-API-Schutzschalter (`LOCKED` / `ARMED`) & Budget-Limits** | **Enthalten** | **Enthalten** |
| **Integrierte Kern-Provider (Gemini, Claude, OpenAI, OpenRouter)** | **Alle 4 enthalten** | **Alle 4 enthalten** |
| **Getrackte Paid-API-Kunden- & Repository-Projekte** | Bis zu **5 Projekte** | **Unbegrenzte Projekte** |
| **Custom-Provider (DeepSeek, Mistral, Ollama, vLLM etc.)** | Bis zu **2 Custom-Provider** | **Unbegrenzte Custom-Provider** |
| **Eigene & datumsabhängige Modell-Tarifregeln** | Bis zu **3 Custom-Modelle** | **Unbegrenzte Custom-Modelle** |
| **Cursor Dashboard Usage-CSV-Import** | Bis zu **500 Zeilen** pro Import | **Unbegrenzter CSV-Massenimport** |
| **Buchhaltungs- & Rechnungs-Datenexporte (`CSV`, `JSON` & `HTML / PDF`)** | Deaktiviert (`HTTP 402` auf alle Exporte) | **Vollständiger UTF-8-BOM CSV-, JSON- & druckfertiger HTML/PDF-Berichtsexport (`/api/export/*`)** |
| **Tarife & Aktivierungsmodi** | **Dauerhaft kostenfrei (`$0.00`)** | Polar.sh Checkout: [**Jährlich (`2,08 $/Monat` — `24,99 $/Jahr`, 58 % sparen)**](https://buy.polar.sh/polar_cl_BPHF2Z8AmhOizEDRbn87n1ynZZDs8jcK9MXle05eXax) · [**Monatlich (`4,99 $/Monat`)**](https://buy.polar.sh/polar_cl_cD8C56yfFsudWCoEfE6Wr8RnROjqU1nZvFocX3ta7cZ) · [**Lifetime (`49,99 $`)**](https://buy.polar.sh/polar_cl_2EcUogc92f06pCVToDHs8lhxPJDNi1EBn7P6K1rB7V3) & 100 % Offline-Keys (`AITT1-PRO-...`) |

### Kommerzielle Pro-Tarife & Checkout (Polar.sh)

| Tarif | Preis | Abrechnungszyklus | Polar.sh Checkout |
| :--- | :--- | :--- | :--- |
| **Jährlich Pro** *(58 % sparen · Bester Wert)* | **`24,99 $/Jahr`** (`~2,08 $/Monat`) | Jährliches Abonnement, jederzeit kündbar | [**Jährlich Pro abonnieren (Polar.sh)**](https://buy.polar.sh/polar_cl_BPHF2Z8AmhOizEDRbn87n1ynZZDs8jcK9MXle05eXax) |
| **Monatlich Pro** | **`4,99 $/Monat`** | Monatliches Abonnement, jederzeit kündbar | [**Monatlich Pro abonnieren (Polar.sh)**](https://buy.polar.sh/polar_cl_cD8C56yfFsudWCoEfE6Wr8RnROjqU1nZvFocX3ta7cZ) |
| **Lifetime Pro** | **`49,99 $`** *(einmalig)* | Dauerhafte Lizenz inkl. aller künftigen Updates | [**Lifetime Pro kaufen (Polar.sh)**](https://buy.polar.sh/polar_cl_2EcUogc92f06pCVToDHs8lhxPJDNi1EBn7P6K1rB7V3) |

---

<a id="9-systemarchitektur-rest-api--sqlite-schema"></a>
<a id="systemarchitektur--datenfluss"></a>
<a id="modern-web-dashboard--accessibility"></a>
<a id="rest-api--sqlite-datenbankschema"></a>
<a id="projektstruktur-qualitaetssicherung--marketplace-build"></a>

## 9. Systemarchitektur, REST-API & SQLite-Schema

Aufgebaut nach einer abhängigkeitsfreien **Ports-and-Adapters-Architektur (Hexagonal Architecture)** mit 100 % Python Standard Library (`tracker/`), fehlerisolierten Plan-Adaptern inkl. Schema-Drift-Überwachung, SQLite WAL (`usage.sqlite3`) und framework-freiem HTML5/CSS/JS (`web/` — native `<dialog>`, Popover API, CSS Container Queries, WCAG 2.2 AA).

<details>
<summary><strong>9.1 Hexagonale Architektur &amp; Datenfluss-Diagramm (Mermaid)</strong></summary>

```mermaid
flowchart TB
    subgraph IDEs["Host-IDEs & Agent-Clients"]
        AGY["Antigravity IDE\n(Weekly Plan + Paid API)"]
        CUR["Cursor IDE\n(Monthly Plan + Paid API)"]
        VSC["VS Code / VSCodium / Windsurf\n(Host-Extensions + Paid API)"]
        CLI["CLI & SDK Clients\n(ai-api, agy, claude, Codex, Continue)"]
    end

    subgraph Hooks["Sanctioned Plan Ingestion (Ledger 1: $0.00)"]
        AGY_H["agy_plan_hook.py\n+ Brain JSONL Scanner"]
        CUR_H["cursor_plan_hook.py\n+ Agent JSONL + Usage CSV"]
        EXT_H["Extension-Scanner\n(Copilot, Claude Code, Codex, Cline, Continue)"]
    end

    subgraph Daemon["Gemeinsamer Detached-Daemon (127.0.0.1:8787)"]
        ING["PlanTranscriptIngestor\n(7 fehlerisolierte Adapter + 30s-Sync)"]
        PRX["MultiProviderTrackingProxy\n(Safety Guard + Virtual Keys + SSE Parser)"]
        CFG["ConfigStore\n(settings.json + secrets.json 0600)"]
        DB[("SQLite3 WAL\nusage.sqlite3")]
    end

    subgraph Upstreams["Upstream LLM Providers (Ledger 2: $ / €)"]
        GEM["Google Gemini API\n(/v1beta & /v1beta/openai)"]
        ANT["Anthropic Messages API\n(/v1/messages)"]
        OAI["OpenAI / OpenRouter / Custom\n(/v1/chat/completions & /v1/responses)"]
    end

    AGY -->|"PostInvocation / Stop"| AGY_H
    CUR -->|"~/.cursor/hooks.json (stop)"| CUR_H
    AGY_H & CUR_H & EXT_H --> ING
    ING -->|"plan_usage_steps"| DB

    AGY & CUR & VSC & CLI -->|"vkey::<project>::<token>"| PRX
    PRX <--> CFG
    PRX -->|"paid_api_requests"| DB
    PRX -->|"Real 0600 API Key"| GEM & ANT & OAI
```

</details>

<details>
<summary><strong>9.2 Modern Web Dashboard &amp; Barrierefreiheit (WCAG 2.2 AA)</strong></summary>

Sowohl unter `http://127.0.0.1:8787` als auch im nativen VS Code Webview ohne schwere Frontend-Frameworks realisiert:
- **Native `<dialog>`-Modale & Popover API:** Einheitliche `<dialog>`-Modale (Endpunkte & Keys mit Ein-Klick-Kopierfunktion, Modell-Tarifeditor, Provider- & Key-Tresor, 4-Tab-Einstellungen [`Schutz & Limits` mit gold umrahmten Paid-API-Kosten- & Token-Limits, `Währung & Vorgaben`, `Plan-Zyklen`, `Diagnose & Daten`] mit Änderungsschutz, API-Testkonsole mit protokollabhängigem Reasoning-Hinweis, Einzelbeleg-Inspektor, Cursor-CSV-Import, Lizenzmanager mit Live-Kontingentanzeige & Kundenabrechnungs-Vorschau sowie Sticky Bug-Bounty- & Feedback-Dialog rechts unten mit einsehbarem anonymisiertem System-Snapshot), plus CSS-Anchor-positionierte Exportmenüs (`popover="auto"`).
- **Responsive CSS Container Queries (`@container`):** Adaptive Komponenten-Layouts (`sources-area`, `quotas-area`, `kpi-area`, `charts-area`, `providers-area`, `table-card`), kreisförmige SVG-Quota-Ringe (`Woche` / `5-Stunden` / `Monat` `%` verbleibend) und paarweise abgestimmte Vollbreiten-SVG-Charts/Heatmaps für schmale IDE-Split-Views bis hin zu Ultra-Wide-Monitoren.
- **Strikte WCAG 2.2 AA & WAI-ARIA Konformität:** Vollständige Tastaturnavigation (`.skip-link`, `:focus-visible`, Pfeiltasten-Steuerung für `role="tablist"` & `role="radiogroup"`), Live-Ansagen (`aria-live="polite"`) sowie universelle Mehrspaltensortierung über alle 7 Analyse- und Katalogtabellen (`aria-sort`, natürliche String-Kollation, 3-stufiger Prioritäts-Reset).

</details>

<details>
<summary><strong>9.3 Vollständige lokale REST-API-Referenz (24 Endpunkte)</strong></summary>

| Methode | Pfad | Beschreibung |
| :--- | :--- | :--- |
| `GET` | `/api/health?ide=<hostIde>` | Liefert Daemon-Status, Version, `paid_api_armed`, maskierten Key-Status, Ausgabenlimits, `ide_context` und `sync_status` (inkl. `adapter_health`). |
| `GET` | `/api/bootstrap?ide=<hostIde>&plan_surface=<surf>` | Initialisierungsdaten für Dashboard & QuickPicks (Einstellungen, Projekte, Ausgaben, `ide_context`, `sync_status`). |
| `GET` | `/api/stats/plan?ide=<hostIde>&surface=<surf>&period=<p>` | IDE-isolierte oder vereinte (`all`) Abo-Plan-Analytik (`weekly`/`monthly`/`mixed`, `by_surface`, `by_model`, `sync_status`). |
| `GET` | `/api/stats/paid?period=<p>&project=<pr>&provider=<pv>&model=<m>` | Paid-API-Kostenanalytik inkl. angereichertem Modell-Katalog (`configured_models`), Provider-Split und Einzel-Requests. |
| `GET` | `/api/ide-connection?project=<projektname>` | Generiert alle projektspezifischen Proxy-URLs und den `virtual_key` (`vkey::<projekt>::<token>`). |
| `GET` | `/api/export/plan.csv` / `/api/export/paid.csv` | UTF-8-BOM CSV-Export der Projekt-Tabellen für Rechnungen und Buchhaltung (erfordert Pro- oder Team-Lizenz). |
| `GET` | `/api/export/plan.json` / `/api/export/paid.json` | Vollständiger JSON-Analytik-Export für Plan- und Paid-Telemetrie (erfordert Pro- oder Team-Lizenz). |
| `GET` | `/api/export/plan.html` / `/api/export/paid.html` | Druckfertiger HTML- / PDF-Audit- & Kundenabrechnungs-Bericht inkl. Aufschlag %, MwSt. % und SHA-256-Prüfsumme (erfordert Pro- oder Team-Lizenz). |
| `POST` | `/api/safety/toggle` | Schaltet `paid_api_armed` (`true` / `false`) um. |
| `POST` | `/api/settings` | Aktualisiert Währungs- (`primary_display`), Sicherheits-, Budget-, IDE-Standard- und Abo-Zyklus-Einstellungen. |
| `POST` | `/api/providers/upsert` / `/api/providers/delete` | Erstellt, aktualisiert oder löscht Provider-Konfigurationen (optional inkl. atomarer `api_key`-Speicherung). |
| `POST` | `/api/models/upsert` / `/api/models/delete` | Erstellt, aktualisiert oder löscht Modell-Tarifregeln vor dem Wildcard-Fallback (`*`). |
| `POST` | `/api/secrets/apikey` | Speichert oder löscht API-Keys einzelner oder mehrerer Provider (`chmod 0600`). |
| `POST` | `/api/plan/sync` | Stößt eine sofortige inkrementelle Synchronisation lokaler IDE-Abo-Transkripte an (`ide`, `exts`, `surface`, `force`). |
| `POST` | `/api/multi-device/sync` | Synchronisiert automatisch Kontostände über IDE `globalState` (`setKeysForSync`) & `.ai-token-tracker/nodes/<device_id>.json` ohne manuelle Konfiguration (kostenlos für Abo & Paid API). |
| `POST` | `/api/plan/quotas` | Hintergrund-Telemetrie-Endpunkt für IDE-Hooks, CLI-Bridges und Extensions zum Aktualisieren oder Zurücksetzen (`action: "upsert"` / `"clear"`) von Live-IDE- und Extension-Modellkontingenten (`%` verbleibend + Reset-Zeiten). |
| `POST` | `/api/plan/cursor/import-csv` | Importiert und dedupliziert offizielle Cursor Dashboard Usage-CSV-Exporte (Free-Limit: 500 Zeilen/Import). |
| `POST` | `/api/playground/chat` | Führt einen expliziten Paid-API-Test-Prompt über den lokalen Tracking-Proxy inkl. Reasoning-Option und Kostenbeleg aus. |
| `GET` | `/api/license/status` | Liefert die aktuelle Lizenzstufe (`free`, `pro`, `team`), Freischaltungen, Live-Kontingentzähler (`usage`) und maskierten Key-Status. |
| `POST` | `/api/license/refresh` | Prüft den aktiven Abostatus online beim Merchant (Polar.sh / Lemon Squeezy) und aktualisiert Kulanzfristen. |
| `POST` | `/api/license/activate` / `/api/license/deactivate` | Aktiviert oder deaktiviert einen kommerziellen Pro-/Team-Lizenzschlüssel (Polar.sh, Lemon Squeezy oder Offline `AITT1-*`). |
| `GET` | `/api/feedback/diagnostics` | Liefert einen anonymisierten, DSGVO-konformen technischen System-Snapshot (`version`, `host_ide`, `ui_surface`, `adapter_health_statuses`, `os_platform`, `is_wsl`, `python_version`, `license_tier` — ohne API-Keys oder Projektnamen). |
| `POST` | `/api/feedback/submit` | Übermittelt automatisch geschwärzte Bug-Reports oder Feedback (optional inkl. Diagnose, Retry und garantiertem Offline-GitHub-/Clipboard-Fallback) für das 1-Monats-Pro-Bug-Bounty-Programm. |
| `POST` | `/api/admin/shutdown` | Beendet den lokalen Daemon-Prozess geordnet für Versions-Upgrades (nur für lokale IDE-Erweiterungen; weist Origin ab). |

</details>

<details>
<summary><strong>9.4 Lokale Speicherpfade &amp; SQLite-WAL-Schema (4 Tabellen)</strong></summary>

Beim Betrieb über die autonome Marketplace- / `.vsix`-Extension werden alle Laufzeitkonfigurationen und Datenbankdateien unter **`~/.config/ai-token-tracker/`** (bzw. `$AI_TRACKER_DATA_DIR`, unter Erhalt bestehender lokaler Installationen) gespeichert:
- `~/.config/ai-token-tracker/config/settings.json` — Aktive Benutzereinstellungen, Custom-Provider und eigene Tarifregeln.
- `~/.config/ai-token-tracker/config/secrets.json` — Isolierter `chmod 0600` Speicher für Provider-API-Keys, Proxy-Token und Lizenzstatus.
- `~/.config/ai-token-tracker/data/usage.sqlite3` — Lokale SQLite-Datenbank im `WAL`-Modus mit vier Tabellen:
  1. **`plan_usage_steps`**: Schritte inkludierter IDE- & Extension-Abonnements (`conversation_id`, `step_index`, `created_at`, `project_name`, `model_name`, `surface` [`antigravity` | `cursor` | `copilot` | `claude-code` | `codex` | `cline` | `continue`], `billing_cycle` [`weekly` | `monthly`], `uncached_input_tokens`, `cached_input_tokens`, `output_tokens`, `total_tokens`, `is_estimated`) mit `UNIQUE(conversation_id, step_index)`.
  2. **`plan_sync_state`**: Inkrementeller Datei-Index (`transcript_path`, `mtime_ns`, `file_size`, `project_name`, `model_name`, `updated_at`) zur Vermeidung redundanter Festplattenzugriffe.
  3. **`plan_live_quotas`**: Dynamische IDE- & KI-Extension-Kontingentfenster (`surface`, `group_id`, `group_label`, `window_id`, `window_label`, `window_minutes`, `remaining_pct`, `used_pct`, `remaining_count`, `limit_count`, `resets_at`, `plan_tier`, `source_method`, `updated_at`) mit automatischem Reset nach Ablauf.
  4. **`paid_api_requests`**: Revisionssicheres Einzelbeleg-Journal aller kostenpflichtigen API-Aufrufe (`request_uid`, `created_at`, `project_name`, `provider`, `model_name`, `endpoint`, `is_stream`, `http_status`, `latency_ms`, alle 6 Token-Kategorien, `pricing_rule_id`, Einzelkosten in USD, `cache_savings_usd`, `total_cost_usd`, `total_cost_eur`, `client_agent`, `error_message`).

</details>

---

<a id="10-fehlerbehebung-entwickler-qa--deinstallation"></a>
<a id="deinstallation"></a>

## 10. Fehlerbehebung, Entwickler-QA & Deinstallation

### Fehlerbehebung & häufige Fragen

- **Extension-Updates & Pinned VSIX vs. Automatische Galerie-Updates:**
  - Aus dem VS Code Marketplace oder aus Open VSX installierte Erweiterungen aktualisieren sich automatisch im Hintergrund und bieten anschließend das direkte Neuladen des Extension Hosts (`workbench.action.restartExtensionHost`) an.
  - Manuell aus einer lokalen `.vsix`-Datei installierte Erweiterungen markiert VS Code als `pinned`; führen Sie `Ctrl+Shift+P` → **`AI Token Tracker: Nach Updates suchen & neue Version laden`** oder `./install.sh --marketplace` aus, um auf automatische Galerie-Updates umzuschalten.
- **Statusleiste zeigt `AI Tracker: Offline`:**
  1. Klicken Sie auf das Statusleisten-Widget oder führen Sie `Ctrl+Shift+P` → **`AI Token Tracker: Hauptmenü & Schnellsteuerung öffnen`** aus, um den automatischen Start anzustoßen.
  2. Öffnen Sie `Ctrl+Shift+P` → **`AI Token Tracker: Erweiterungs- & Daemon-Logs anzeigen`**, um die Startprotokolle einzusehen.
- **Hinweis „Python 3.10+ required“:**
  - Installieren Sie Python 3.10 oder neuer von [python.org/downloads](https://www.python.org/downloads/) (unter Windows mit aktivierter Option **„Add Python to PATH“**) oder wählen Sie über **`AI Token Tracker: Python 3 Interpreter auswählen`** einen vorhandenen Interpreter aus.
- **Port-Konflikt auf Port 8787:**
  - Ändern Sie in den IDE-Einstellungen `"aiTokenTracker.apiPort": 8788`; Extension und Daemon binden sich automatisch an den neuen Port.

### Automatisierte Qualitätssicherung & VSIX-Build (Lokaler Quellcode-Checkout)

```bash
# Alle drei automatisierten Test-Suiten ausführen (Backend E2E, Frontend/WCAG/i18n-Audit, Release & OPC-VSIX-Prüfung)
python3 tests/test_backend_e2e.py
node tests/test_frontend_ui.mjs
python3 tests/test_release_pipeline.py

# Autonomes Open Packaging Conventions (.vsix) Paket bauen: vscode-extension/ai-token-tracker-1.2.1.vsix
python3 vscode-extension/build_vsix.py
```

### Deinstallation

- **Über die IDE:** Rechtsklick auf **AI Token & Cost Tracker** in der Extensions-Ansicht → **Deinstallieren** (über **`AI Token Tracker: Hintergrund-Service beenden`** können Sie zuvor den gemeinsamen Hintergrund-Daemon stoppen).
- **Über das Standalone-Skript (`./uninstall.sh`):**
  ```bash
  # Hintergrunddienst stoppen sowie CLI-Symlinks und IDE-Hooks entfernen (SQLite-Historie bleibt erhalten)
  ./uninstall.sh

  # Vollständige Entfernung inklusive lokaler SQLite-Datenbank, Einstellungen und chmod 0600 Secrets
  ./uninstall.sh --purge-data
  ```

---

<a id="11-haeufig-gestellte-fragen-faq"></a>

## 11. Häufig gestellte Fragen (FAQ)

### Wie kann ich den Token-Verbrauch von Claude Code, Cursor, GitHub Copilot und Antigravity zentral verfolgen?
Installieren Sie die autonome Erweiterung **AI Token & Cost Tracker** aus dem [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=VladyslavVitko.ai-token-cost-tracker) oder von [Open VSX](https://open-vsx.org/extension/VladyslavVitko/ai-token-cost-tracker). Der gemeinsame lokale Daemon (`127.0.0.1:8787`) erfasst automatisch lokale Sitzungsprotokolle aus 7 Quellen (`antigravity`, `cursor`, `copilot`, `claude-code`, `codex`, `cline`, `continue`) — streng isoliert pro nativer IDE und gebündelt im Browser-Hub.

### Wie verhindert AI Token & Cost Tracker versehentliche Paid-API-Kosten oder kostspielige Agenten-Schleifen?
Der lokale Reverse Proxy startet im Zustand **`GESPERRT`** (`paid_api_armed: false`) und lehnt kostenpflichtige API-Aufrufe mit `HTTP 403` ab, bis Sie ihn aktiv freigeben. Auch im freigegebenen Modus blockieren harte UTC-Tages- und Monatslimits für USD und Tokens weitere Aufrufe sofort mit `HTTP 429` — ohne stillen Fallback von erschöpften IDE-Abos.

### Werden Prompts, Quellcode oder API-Schlüssel an externe Server übertragen?
Nein. Die Architektur ist zu 100 % lokal (Local-First) und DSGVO-konform ohne jede Cloud-Telemetrie (siehe [PRIVACY.md](./PRIVACY.md) und [SECURITY.md](./SECURITY.md)). Nutzungsdaten liegen lokal in SQLite WAL (`usage.sqlite3`) und Provider-API-Keys verbleiben in `chmod 0600` `secrets.json` auf Ihrem Rechner. Der optionale Multi-Geräte-Sync anonymisiert Projektnamen standardmäßig per irreversibolem `SHA-256`.

### Worin liegt der Unterschied zu reinen Log-Parsern (`ccusage`, CodeBurn) oder Cloud-Proxies (Helicone, Langfuse, LiteLLM)?
Passive CLI-Tracker lesen nur vergangene Logs und können laufende API-Kosten nicht stoppen; Cloud-Proxies leiten Prompts über fremde Server, und klassische Gateways erfordern Docker oder Datenbank-Server. **AI Token & Cost Tracker** vereint beides in einer abhängigkeitsfreien IDE-Extension: `$0.00` Abo-Analytik für 7 Quellen plus aktiver lokaler Circuit-Breaker-Proxy für Gemini, Claude, OpenAI, OpenRouter und eigene Endpunkte.

### Welche LLM-Provider und Modelle werden direkt unterstützt?
Vier Kern-Provider sind integriert — **Google Gemini** (nativ & OpenAI-kompatibel inkl. Thinking-Tokens und datumsabhängigen Tarifen), **Anthropic Claude** (Split-Event-SSE inkl. `1.25×` Cache Write & `0.10×` Cache Read Netto-Ersparnis), **OpenAI** (`/v1/chat/completions` & `/v1/responses`) und **OpenRouter** — plus beliebig viele eigene OpenAI-, Anthropic- oder Gemini-Endpunkte wie **DeepSeek, Mistral, xAI, Groq, Ollama, vLLM und LM Studio**.

### Wie rechnen Freelancer und Agenturen KI-API-Kosten pro Kundenprojekt ab?
Jedes Repository nutzt seine lokale Projekt-URL (`http://127.0.0.1:8787/p/<projekt>/v1`) samt virtuellem Schlüssel (`vkey::<projekt>::<token>`) über `ai-api`, SDKs oder IDE-Plugins. Jeder Request wird in USD und EUR protokolliert; die Commercial Pro Edition exportiert UTF-8-BOM CSV, JSON und druckfertige HTML/PDF-Kundenberichte mit Aufschlag %, MwSt. % und SHA-256-Prüfsumme.

### Was bietet die kostenlose Free Community Edition im Vergleich zur Pro-Edition?
Die **Free Community Edition** ist dauerhaft kostenlos und bietet unbegrenzte `$0.00` IDE-Abo-Analytik für alle 7 Quellen, kostenlosen Zero-Config Multi-Geräte-Sync über 2+ Rechner, Paid-API-Schutzschalter und Budget-Limits, alle 4 Kern-Provider, bis zu 5 Paid-API-Projekte, 2 Custom-Provider, 3 eigene Tarifregeln und 500 Zeilen pro Cursor-CSV-Import. **Commercial Pro** (`24,99 $/Jahr`, `4,99 $/Monat` oder `49,99 $` Lifetime via Polar.sh) schaltet unbegrenzte Projekte, Provider, Regeln, Massen-CSV-Importe und CSV/JSON/HTML-PDF-Exporte frei.

### Welche Systemvoraussetzungen und maschinenlesbaren Metadaten gibt es?
Ausschließlich **Python 3.10+** mit 100 % Python Standard Library (`0 pip`- und `0 npm`-Laufzeitpakete) unter Windows 10/11 (nativ & WSL2), macOS und Linux. Maschinenlesbare Projekt-Indizes und Richtlinien stehen direkt bereit: [`llms.txt`](./llms.txt), [`llms-full.txt`](./llms-full.txt), [`CITATION.cff`](./CITATION.cff), [`SECURITY.md`](./SECURITY.md), [`PRIVACY.md`](./PRIVACY.md) und [`LICENSE.md`](./LICENSE.md).
