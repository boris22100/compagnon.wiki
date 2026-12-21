# API, Prometheus & Alertes

## Endpoints HTTP

| Méthode & Route | Auth | Description |
|---|---|---|
| `GET /api/health` | Public | Sonde minimale `{"status":"ok"}` pour le `HEALTHCHECK` |
| `GET /api/status` | Session / Basic | Version, mode, état WebSocket, canaux d'alertes et compteurs |
| `GET /api/auth/status` | Public | État de l'authentification et de la session courante |
| `POST /api/auth/login` | Public | Ouverture de session (cookie `HttpOnly`, anti brute-force) |
| `POST /api/auth/logout` | Session | Révocation de la session courante |
| `GET /api/sites` | Session / Basic | Liste des sites exposés par le contrôleur |
| `GET /api/audit` | Session / Basic | Audit complet + checklist (`?site=...&lang=fr\|en\|es`) |
| `GET /api/unifi/snapshot` | Session / Basic | Snapshot brut enrichi (`?site=...`, mis en cache `SNAPSHOT_CACHE_SECS`) |
| `GET /api/mutes` | Session / Basic | Liste des constats ignorés actifs (`?site=...`) |
| `POST /api/mutes` | Session / Basic | Met un constat en sourdine (motif + durée en jours ou permanent) |
| `DELETE /api/mutes/{finding_id}` | Session / Basic | Réactive un constat ignoré |
| `GET /api/history` | Session / Basic | Historique des 30 derniers snapshots (`?site=...`) |
| `GET /api/analytics` | Session / Basic | Baselines EWMA/Z-score 7j, profil horaire et impacts Avant/Après |
| `GET /api/events` | Session / Basic | Événements temps réel WebSocket enregistrés |
| `GET /api/blueprint/latest` | Session / Basic | Dernier plan cible (`?lang=fr\|en\|es`) |
| `POST /api/blueprint` | Session / Basic | Enregistre un plan cible et renvoie les recommandations (`?lang=...`) |
| `GET /api/export` | Session / Basic | Rapport téléchargeable (`?format=md\|json&site=...&lang=fr\|en\|es`) |
| `POST /api/notify/test` | Session / Basic | Envoie une notification de test sur les canaux configurés |
| `GET /metrics` | Bearer / Basic | Métriques au format Prometheus |

## Scrape Prometheus (`/metrics`)

Si `METRICS_TOKEN` est défini dans `.env`, configurez Prometheus avec l'en-tête Bearer :

```yaml
scrape_configs:
  - job_name: compagnon-unifi
    scrape_interval: 60s
    authorization:
      type: Bearer
      credentials: "votre-metrics-token"
    static_configs:
      - targets: ["192.168.1.23:8080"]
```

## Canaux d'alertes proactives

Plusieurs canaux peuvent être activés simultanément (préférez toujours `https://` ; un avertissement est journalisé au démarrage si un webhook utilise `http://`) :

| Variable | Description |
|---|---|
| `ALERT_MIN_SEVERITY` | Seuil minimal d'alerte : `critical`, `warning` (défaut) ou `info` |
| `ALERT_COOLDOWN_SECS` | Anti-spam par clé d'alerte en secondes (`1800` par défaut) |
| `NOTIFY_DISCORD_URL` | URL de Webhook Discord |
| `NOTIFY_NTFY_URL` / `NOTIFY_NTFY_TOKEN` | URL complète du topic ntfy (+ jeton Bearer optionnel) |
| `NOTIFY_GOTIFY_URL` / `NOTIFY_GOTIFY_TOKEN` | URL de l'instance Gotify + token applicatif |
| `NOTIFY_WEBHOOK_URL` | Webhook JSON générique (`POST`) |
| `NOTIFY_INSECURE_TLS` | `false` par défaut ; mettre `true` uniquement pour un webhook interne auto-signé |
