---
name: docker-mastodon-fediverse-status
description: "Repo ist auf das neue Forgejo umgezogen; CI mit Release-Workflow nach dem Muster von docker-traefik-proxy; Stack läuft produktiv"
updated: 2026-12-15
---

## Aktueller Stand — 2026-12-15

**Aktives Issue:** keines
**Nächster Schritt:** Video-Upload auf dem Live-Server testen (noch nicht geprüft). Releases per Tag `vJJJJ-MM-X` (siehe `CICD-Actions.md`).
**Blocker / Offene Fragen:** keine
**Stolperfallen:**
- Login, Text-Beiträge und Bild-Upload laufen produktiv. Die Berechtigungs-Stolperfallen beim Erststart (Elasticsearch, `web`/`sidekiq`, Postgres-Dot-File-Reste) sind gelöst und in `README.md` Abschnitt 7 dokumentiert.
- Der Push-Mirror löscht Branches, die es nur auf GitHub gibt. Dependabot-PRs sind nur Hinweise, Updates immer im Forgejo umsetzen.
- Die Historie wurde am 2026-12-15 neu begonnen; frühere Commits und die PRs #1/#2 gibt es nur im alten Repo.

## Offene Themen

### Versionen der CI-Werkzeuge

Gitleaks, Trivy, Semgrep, die Semgrep-Constraints und das Job-Image sind in `.forgejo/` fest eingetragen.

**Warum:** Feste Versionen und Prüfsummen. Dependabot meldet diese Einträge nicht.
**Anwenden:** Von Hand aktualisieren, nur auf mindestens zwei Wochen alte Versionen, Prüfsummen mit anpassen.

## Streng beachten (prüft kein Test)

- `.env` ist ein Template mit Platzhaltern. Echte Zugangsdaten gehören nur in `.env.local` auf dem Server.
- `LOCAL_DOMAIN` lässt sich nach dem Start nicht mehr ändern (siehe `Projekt.md`).
- Das Repo bleibt auf GitHub **privat**, solange es nicht ausdrücklich veröffentlicht wird.
