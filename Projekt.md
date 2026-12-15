<!-- Projekt.md - Mastodon - START -->
# Docker Stack: Mastodon (WSC Standard Stack)

Selbst gehosteter Mastodon-Server (Fediverse/ActivityPub) auf Basis der offiziellen
`ghcr.io/mastodon/mastodon`- und `ghcr.io/mastodon/mastodon-streaming`-Images. Für den
persönlichen Gebrauch (Einzel-/Kleinstnutzung), Resource-Limits entsprechend schlank
dimensioniert.

## Services
- **db**: PostgreSQL 17
- **redis**: Redis 7 – **eine** Instanz für Cache + Sidekiq-Queue + Streaming-PubSub
  (`noeviction`, siehe Kommentar im `docker-compose.yml`)
- **elasticsearch**: Elasticsearch 8 (Volltextsuche, offiziell unterstützt), `xpack.security`
  deaktiviert (kein Traefik-Zugriff, rein intern)
- **web**: Mastodon Web (Puma, Port 3000), Traefik-Einstieg, Ofelia-Wartungscronjobs
- **streaming**: Mastodon Streaming-API (Node.js, Port 4000), eigener Traefik-Router für
  `/api/v1/streaming`
- **sidekiq**: Hintergrund-Jobs (Zustellung, Medien-Verarbeitung, Benachrichtigungen)
- **backup-helper**: idle alpine, Ziel für das Ofelia-Datei-Backup (Medien)

## Integrationen (zentrale Stacks)
- **Traefik**: Routing/TLS via `traefik_proxy_network` – zwei Router (`web` = alles außer
  `/api/v1/streaming`, `streaming` = `/api/v1/streaming` mit höherer Priorität)
- **Autoheal**: `autoheal=true` auf allen Services mit Healthcheck
- **Ofelia**: Mastodon-Wartung über `tootctl` (Medien-Cache, verwaiste Anhänge,
  Preview-Cards, verwaiste Remote-Accounts) auf `web` + Datei-Backup auf `backup-helper`
- **shyim/docker-backup**: DB-Backup (Label auf `db`, Typ `postgres`)

## Wichtige Hinweise / Besonderheiten

- **`LOCAL_DOMAIN` (= `PRIMARY_DOMAIN`) kann nach dem Go-Live nicht mehr sicher geändert
  werden** – betrifft Federation und alle Account-Handles. Vor dem ersten Start final
  festlegen.
- **Registrierung ist standardmäßig NICHT offen.** Neue Konten müssen manuell freigegeben
  werden (`registrations_mode = approved`). Das ist eine Laufzeit-Einstellung in der
  Datenbank, keine `.env`-Variable – wird einmalig nach dem Erststart per `tootctl` gesetzt
  (siehe `README.md`, Abschnitt „Installation“).
- **Redis**: anders als bei anderen WSC-Stacks (z. B. Shopware) gibt es hier nur eine
  einzige Redis-Instanz für alles – das ist die offizielle Mastodon-Vorgabe. Zwingend
  `maxmemory-policy noeviction`, da Redis auch als Sidekiq-Job-Queue dient.
- **Elasticsearch**: `xpack.security.enabled=false` wie in der offiziellen Mastodon-Vorlage
  – der Service ist nur intern erreichbar (kein Traefik-Label, kein Host-Port).
- **Medien-Speicherung**: lokal per Bind-Mount (`volumes/public-system`), kein S3/Objekt­
  speicher. Backup läuft über den Ofelia-Datei-Backup-Mechanismus (`backup-helper`).
- **`ACTIVE_RECORD_ENCRYPTION_*`**: nach dem ersten Produktivstart nie mehr ändern, sonst
  sind verschlüsselte Bestandsdaten nicht mehr lesbar.
- **`MASTODON_VERSION`**: steuert `web`, `streaming` und `sidekiq` zentral über eine
  einzige `.env`-Variable. Vor einem Versions-Update immer den Mastodon-Changelog prüfen
  (Breaking Changes, Migrations).

## Doku
<https://docs.joinmastodon.org/admin/config/>
<https://docs.joinmastodon.org/admin/tootctl/>
<!-- Projekt.md - Mastodon - ENDE -->
