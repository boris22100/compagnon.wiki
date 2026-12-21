# Bienvenue sur le Wiki de Compagnon UniFi

**Compagnon UniFi** est un service web auto-hébergé en **Rust**, **Svelte 5** et **Docker** conçu comme outil d'audit, de dimensionnement et de supervision **strictement lecture seule** pour UniFi Network.

L'application est entièrement traduite en **Français**, **English** et **Español** (`FR | EN | ES`), dispose d'un thème sombre/clair et fonctionne avec **zéro CDN**.

## Sommaire

1. **[Installation & Configuration](Installation-et-Configuration)** — Docker Compose, mode démo, table complète des variables `.env` et compte UniFi *View Only*.
2. **[Sécurité, TLS & Reverse Proxy](Securite-TLS-et-Reverse-Proxy)** — Certificat CA local (`UNIFI_CA_CERT`), authentification par sessions HMAC-SHA256, `TRUSTED_PROXIES`, rate limiting et vérification SLSA/SBOM.
3. **[API, Prometheus & Alertes](API-Metrics-et-Alertes)** — Endpoints REST, export multilingue, endpoint `/metrics` et configuration Discord / ntfy / Gotify / Webhook.
