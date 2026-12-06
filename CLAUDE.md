# CLAUDE.md – paperless-ngx (Apotheken-Fork)

Fork von [paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) (Dokumentenmanagement mit OCR,
Volltextsuche, Auto-Klassifizierung). Soll **intern in einer Apotheke** genutzt werden. Dokumente können
**Gesundheitsdaten (Art. 9 DSGVO)** enthalten. **Datenschutz hat Vorrang vor allem anderen.**

Zusätzlich gelten [AGENTS.md](AGENTS.md) und [CONTRIBUTING.md](CONTRIBUTING.md) (u. a. **keine PRs/Issues/Kommentare im Upstream-Projekt**).

## Stack

- Backend: Python ≥ 3.11, Django + DRF, Celery (Redis/Valkey), Granian; `src/` (`documents`, `paperless`, `paperless_mail`, `paperless_ai`)
- Frontend: Angular, `src-ui/`, Paketmanager `pnpm`
- Abhängigkeiten: `uv` (`pyproject.toml`, `uv.lock`); System-Tools für OCR: tesseract, ghostscript, unpaper, qpdf, poppler-utils
- DB: SQLite (Default) oder PostgreSQL/MariaDB; Deployment per Docker (`Dockerfile`, `docker/compose/`)
- Doku: `docs/` (Zensical); Basis-Branch für Code: `dev`

## Build & Tests (in Claude-Code-Cloud-Container verifiziert)

```bash
# System-Pakete (als root)
apt-get update && apt-get install -y unpaper tesseract-ocr ghostscript poppler-utils qpdf libmagic1
# Python-Abhängigkeiten. torch kommt von download.pytorch.org, das im Container-Proxy gesperrt ist
# -> torch auslassen (nur für paperless_ai-Embeddings nötig)
UV_LINK_MODE=copy uv sync --group testing --frozen --no-install-package torch
# Schnelle Teilmenge (~1 min, 4 Kerne)
cd src && ../.venv/bin/pytest paperless/tests -q --no-cov -p no:sugar -o addopts="" -n 4
# Gezielt: ../.venv/bin/pytest documents/tests/test_api_documents.py -q --no-cov -o addopts=""
```

- `-o addopts=""` schaltet Coverage-/Junit-Reports aus `pyproject.toml` ab (schneller, keine Dateien).
- Nicht `uv run` verwenden, solange torch fehlt: `uv run` versucht erneut zu synchronisieren und scheitert am pytorch-Download. Stattdessen `../.venv/bin/pytest`.
- Gesamtlauf `../.venv/bin/pytest documents/tests paperless_mail/tests paperless_ai/tests paperless/tests -n 4 --no-cov -o addopts=""`
  dauert ca. 4–5 min. Bekannte Fehlschläge im Cloud-Container (Umgebung, kein Code-Fehler):
  - Als root: Tests, die mit `chmod 000` „nicht lesbar/schreibbar“ simulieren (`test_checks`, `test_sanity_check`, `test_management_importer`/`_exporter`, `test_file_handling::..._missing_permissions`).
  - Ohne torch: `paperless_ai/tests/test_embedding.py` (HuggingFace-Tests).
  - Ohne DNS/Internet: `test_workflows.py::TestWebhookSend::test_send_webhook_data_or_json`.
  - Ungeklärt (vermutlich qpdf-Version 11.9): `test_parsers.py::TestMakeThumbnailFromPdf::test_qpdf_repair_produces_real_thumbnail`.
- Volle Suite wie CI: `cd src && uv run pytest` (Marker `live`, `gotenberg`, `tika`, `greenmail` brauchen externe Dienste).
- Frontend (nicht im Container verifiziert): `cd src-ui && pnpm install && pnpm test && pnpm lint`.
- Formatierung/Lint: `uv run prek run --files <geänderte Dateien>` (ruff, prettier u. a.).

## Code-Konventionen

- Kleine, fokussierte Änderungen; bestehende Muster befolgen; keine Refactorings/Formatierungen nebenbei.
- Python: ruff (Format + Lint), Typ-Hints, pytest-Stil-Tests in `src/<app>/tests/`. Verhaltensänderungen brauchen Tests.
- Upstream-Code möglichst nicht umbauen (Merge-Fähigkeit mit Upstream erhalten); Anpassungen bevorzugt über Konfiguration.
- KI-generierte Änderungen im PR kennzeichnen.

## Datenschutz-Regeln (verbindlich)

1. **Niemals echte Personen-, Patienten-, Kunden- oder Mitarbeiterdaten** anlegen, committen, loggen oder in Tests/Fixtures/Beispiele/Screenshots übernehmen. Nur synthetische Testdaten (z. B. `faker`, erfundene Namen, „Max Mustermann“).
2. **Keine Secrets** (Passwörter, Tokens, API-Keys, `PAPERLESS_SECRET_KEY`, Mail-/OAuth-Zugangsdaten) und **keine echten Hostnamen/IPs/URLs** der Apotheke ins Repo. Platzhalter wie `example.invalid`, `change-me` verwenden.
3. **Keine Issues, PRs oder Kommentare im Upstream-Projekt.** PRs nur an den Fork:
   `gh pr create --repo Apocode2025/paperless-ngx --base dev` (ohne `--repo` zielt `gh` auf Upstream!).
4. **Nicht auf den Default-Branch (`dev`) pushen**, immer Feature-Branches.
5. Niemals echte Dokumente, Exporte (`/export/`), Medien (`/media/`), Daten (`/data/`, enthält DB, Suchindex, Logs), `consume/`, DB-Dumps oder Log-Dateien committen – siehe `.gitignore`.
6. Die versionierte `.env` enthält nur `COMPOSE_PROJECT_NAME`; dort **nie** Secrets eintragen. Echte Werte in `docker-compose.env` / `paperless.conf` (beide ignoriert).
7. Keine Funktion einbauen, die Dokumentinhalte an externe Dienste schickt (Cloud-KI, Cloud-OCR, Webhooks), ohne ausdrückliche Freigabe.
8. Secret-Scan: `.github/workflows/secret-scan.yml` (gitleaks) läuft bei Push/PR. Lokal: `gitleaks git --redact --log-opts="origin/dev..HEAD" .`

## Datenschutz-Befunde: „Nach Hause telefonieren“ & Defaults

Keine Telemetrie, Analytics, Sentry oder Tracking gefunden. Frontend lädt keine externen CDNs/Fonts/Skripte
(alles lokal gebündelt, inkl. pdf.js). Externe Verbindungen entstehen nur durch die folgenden Punkte.

### Externe Verbindungen

| Thema                                                                                                                                     | Default                                                                                                                                     | Abschalten / Härten                                                                                                                                                                                                          |
| ----------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Update-Check / Release-Notes** – Server ruft `api.github.com` (`/api/remote_version/`, `/api/release_notes/`, `src/documents/views.py`) | UI-Einstellung aus; **jeder Benutzer kann sie in den Einstellungen einschalten**; die API-Endpunkte selbst prüfen die Einstellung **nicht** | `PAPERLESS_ENABLE_UPDATE_CHECK=false`; zusätzlich Egress zu `api.github.com` sperren oder beide Pfade im Reverse-Proxy blocken                                                                                               |
| **KI/LLM** (`paperless_ai`): sendet Dateiname, bis 4000 Zeichen Inhalt, Notizen, Custom Fields an LLM/Embedding-Backend                   | `PAPERLESS_AI_ENABLED=false`; bei `openai-like` ohne Endpoint → **api.openai.com**                                                          | aus lassen; wenn nötig nur lokales Ollama mit explizitem `PAPERLESS_AI_LLM_ENDPOINT`/`PAPERLESS_AI_LLM_EMBEDDING_ENDPOINT`. **Achtung:** Admins können KI auch über die DB-Konfiguration (Admin → Konfiguration) einschalten |
| **HuggingFace-Embeddings** lädt Modell zur Laufzeit von huggingface.co                                                                    | nur wenn Embedding-Backend `huggingface`                                                                                                    | Modell vorab in `DATA_DIR/hf_cache` ablegen, `HF_HUB_OFFLINE=1`                                                                                                                                                              |
| **Remote-OCR** (Azure Document Intelligence) – ganzes Dokument geht in die Cloud                                                          | aus (`PAPERLESS_REMOTE_OCR_ENGINE` leer)                                                                                                    | leer lassen; auch DB-Konfiguration prüfen                                                                                                                                                                                    |
| **OCR-Sprachen**: `PAPERLESS_OCR_LANGUAGES` installiert beim Container-Start per `apt-get` nach                                           | ungesetzt (deu/eng vorinstalliert)                                                                                                          | nicht setzen oder eigenes Image bauen                                                                                                                                                                                        |
| **Workflow-Webhooks / E-Mail-Aktionen** können Dokumente an beliebige Ziele senden                                                        | möglich für Admins; `PAPERLESS_WEBHOOKS_ALLOW_INTERNAL_REQUESTS=true`                                                                       | Workflows reviewen; `PAPERLESS_WEBHOOKS_ALLOWED_SCHEMES=https`; Egress-Filter                                                                                                                                                |
| **Mail-OAuth** (Gmail/Outlook)                                                                                                            | aus (nur mit `PAPERLESS_GMAIL_OAUTH_*`/`PAPERLESS_OUTLOOK_OAUTH_*`)                                                                         | nicht konfigurieren bzw. AVV prüfen                                                                                                                                                                                          |
| Tika/Gotenberg                                                                                                                            | `PAPERLESS_TIKA_ENABLED=false`                                                                                                              | in den `*-tika`-Compose-Dateien in internem Netz ohne Internet – so beibehalten                                                                                                                                              |
| Docker-Images `:latest` von ghcr.io/docker.io                                                                                             | –                                                                                                                                           | Versionen pinnen                                                                                                                                                                                                             |

### Defaults mit Datenschutzrelevanz (nach Schwere)

- **Hoch – keine Verschlüsselung at rest:** Originale, Archiv, Thumbnails (`media/`), Suchindex, DB, Klassifikator, LLM-Index (`data/`) liegen im Klartext → Volume-/Festplattenverschlüsselung. Exporte nur mit `document_exporter --passphrase`.
- **Hoch – Standard-DB-Passwörter** in `docker/compose/*.yml` (`POSTGRES_PASSWORD: paperless`, `MARIADB_*: paperless`, `PAPERLESS_DBPASS` Default `paperless`) → ändern.
- **Hoch (falls gesetzt) – `PAPERLESS_AUTO_LOGIN_USERNAME`** meldet jeden Besucher automatisch an → nie setzen. Ebenso `PAPERLESS_ENABLE_HTTP_REMOTE_USER` nur hinter Proxy, der den Header entfernt.
- **Mittel – Logging:** Datei-Logger stehen fest auf DEBUG (`src/paperless/settings/__init__.py`, `LOGGING`); geloggt werden u. a. Dateinamen, Mail-Betreff/Absender. Ablage `PAPERLESS_LOGGING_DIR` (Default `DATA_DIR/log`), Rotation nur nach Größe (`PAPERLESS_LOGROTATE_MAX_SIZE`, `..._MAX_BACKUPS`), keine zeitliche Löschung → Aufbewahrung extern regeln (Löschkonzept).
- **Mittel – Audit-Log** `PAPERLESS_AUDIT_LOG_ENABLED=true` (gut für Nachvollziehbarkeit), speichert aber geänderte Feldwerte unbegrenzt → im Löschkonzept berücksichtigen.
- **Mittel – Host/Cookies:** ohne `PAPERLESS_URL`/`PAPERLESS_ALLOWED_HOSTS` gilt `ALLOWED_HOSTS=["*"]`; `PAPERLESS_COOKIE_SECURE=false`; Session 3 Wochen (`PAPERLESS_SESSION_COOKIE_AGE`, `PAPERLESS_ACCOUNT_SESSION_REMEMBER=true`) → `PAPERLESS_URL=https://…`, `PAPERLESS_COOKIE_SECURE=true`, kürzere Sessions; HSTS/CSP im Reverse-Proxy (setzt die App nicht).
- **Mittel – Port** `8000:8000` bindet in den Compose-Dateien auf alle Interfaces → `127.0.0.1:8000:8000` hinter TLS-Proxy.
- **Mittel – Freigabelinks** (`/share/<slug>`, ohne Login) können ohne Ablaufdatum erstellt werden → Berechtigung einschränken, regelmäßig prüfen.
- **Mittel – Admin-Bootstrap:** `PAPERLESS_ADMIN_PASSWORD` bleibt in der Container-Umgebung → nach erstem Start entfernen.
- **Mittel – Celery Flower** (`PAPERLESS_ENABLE_FLOWER`) ohne Auth, zeigt Task-Argumente (Dateinamen) → nicht aktivieren.
- **Mittel – Social Login:** `PAPERLESS_SOCIALACCOUNT_ALLOW_SIGNUPS` Default `true` → bei SSO auf `false`.
- **Mittel – Papierkorb:** `PAPERLESS_EMPTY_TRASH_DELAY=30` Tage; mit `PAPERLESS_EMPTY_TRASH_DIR` werden gelöschte Dateien unbefristet aufbewahrt → nicht setzen.
- **Niedrig – Redis/Valkey ohne Passwort** (nur internes Compose-Netz); `PAPERLESS_DBSSLMODE=prefer` → bei entfernter DB `verify-full`.
- **Niedrig – Temp-Dateien** in `PAPERLESS_SCRATCH_DIR` (Default `/tmp/paperless`).
- **Unkritisch:** `PAPERLESS_DEBUG` Default aus (nie produktiv aktivieren); `PAPERLESS_SECRET_KEY` hat keinen Default und `change-me` wird beim Start abgelehnt.

### Empfohlene Basis-Konfiguration (Platzhalter!)

```env
PAPERLESS_URL=https://paperless.example.invalid
PAPERLESS_SECRET_KEY=<zufällig, nicht im Repo>
PAPERLESS_ENABLE_UPDATE_CHECK=false
PAPERLESS_AI_ENABLED=false
PAPERLESS_COOKIE_SECURE=true
PAPERLESS_SOCIALACCOUNT_ALLOW_SIGNUPS=false
PAPERLESS_WEBHOOKS_ALLOWED_SCHEMES=https
PAPERLESS_OCR_LANGUAGE=deu
# NICHT setzen: PAPERLESS_AUTO_LOGIN_USERNAME, PAPERLESS_ENABLE_FLOWER, PAPERLESS_REMOTE_OCR_ENGINE,
#               PAPERLESS_DEBUG, PAPERLESS_EMPTY_TRASH_DIR
```

Für den Betrieb zusätzlich: Egress der App-Container auf das Nötige beschränken (kein Internet nötig, wenn
KI/Update-Check aus), Backups verschlüsselt, AVV/DSFA mit Datenschutzbeauftragten abstimmen.
