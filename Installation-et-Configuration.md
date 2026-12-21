# Installation & Configuration

## Démarrage rapide (Docker Compose)

```bash
git clone https://github.com/boris22100/compagnon.git
cd compagnon
cp .env.example .env
# Éditer .env selon votre environnement
docker compose up -d
```

L'image officielle multi-architecture (`linux/amd64` et `linux/arm64`) est publiée sur `ghcr.io/boris22100/compagnon:latest`.

### Tester sans matériel UniFi

Définissez `UNIFI_MOCK=true` dans `.env` pour activer un jeu de données multi-sites simulé (AP, radios, clients faibles, UPnP, événements WebSocket).

## Préparer les accès UniFi (lecture seule)

1. **Clé API officielle v1 (obligatoire) :**
   Dans UniFi Network → *Settings → Control Plane → Integrations* (ou *System → Integrations*), créez une clé API et reportez-la dans `UNIFI_API_KEY`.
2. **Compte local *View Only* (recommandé — Classic API) :**
   Dans *Admins & Users*, créez un compte local dédié avec le rôle **View Only** (sans 2FA) et renseignez `UNIFI_CLASSIC_USER` et `UNIFI_CLASSIC_PASSWORD`.
   Cet accès en lecture seule débloque :
   - La télémétrie radio profonde (canaux, largeurs, puissances TX, occupation canal, voisinage 2.4 GHz).
   - L'enrichissement des clients (SSID, bande, AP, signal dBm, VLAN, fabricant OUI).
   - L'audit sécurité réseau (UPnP, redirections de ports).
   - Le flux temps réel WebSocket (radars DFS, roaming ping-pong, boucles de déconnexion IoT).

> Le slug interne du site Classic est résolu automatiquement via `GET /api/self/sites`. Ne définissez `UNIFI_CLASSIC_SITE` que si votre contrôleur héberge plusieurs sites.

## Référence des variables d'environnement

### Serveur & Collecte

| Variable | Défaut | Description |
|---|---|---|
| `BIND_IP` | `127.0.0.1` | Adresse d'exposition côté hôte Docker (et d'écoute du binaire hors Docker) |
| `PORT` | `8080` | Port HTTP |
| `LISTEN_IP` | *(auto)* | Force l'adresse d'écoute interne (`0.0.0.0` dans Docker, `127.0.0.1` hors Docker) |
| `DB_PATH` | `/data/compagnon.db` | Chemin de la base SQLite WAL |
| `POLL_INTERVAL_SECS` | `300` | Intervalle de collecte automatique en secondes (minimum `30`) |
| `SNAPSHOT_CACHE_SECS` | `15` | Durée du cache court du snapshot UniFi (max `300`, `0` pour désactiver) |
| `RUST_LOG` | `compagnon=info` | Niveau de logs (`info`, `debug`, `warn`) |

### Connexion UniFi

| Variable | Défaut | Description |
|---|---|---|
| `UNIFI_MOCK` | `false` | Active le mode démo sans contrôleur |
| `UNIFI_URL` | *(vide)* | URL du contrôleur (ex. `https://192.168.1.1`) |
| `UNIFI_API_KEY` | *(vide)* | Clé API d'intégration UniFi v1 |
| `UNIFI_SITE_ID` | *(vide)* | ID/nom du site par défaut (optionnel) |
| `UNIFI_INSECURE_TLS` | `false` | Désactive la vérification TLS (déconseillé ; préférer `UNIFI_CA_CERT`) |
| `UNIFI_CA_CERT` | *(vide)* | Chemin vers un certificat CA/serveur PEM monté dans le conteneur |
| `UNIFI_CLASSIC_USER` | *(vide)* | Utilisateur local UniFi *View Only* |
| `UNIFI_CLASSIC_PASSWORD` | *(vide)* | Mot de passe local UniFi *View Only* |
| `UNIFI_CLASSIC_SITE` | *(vide)* | Surcharge manuelle du slug de site Classic (optionnel) |

### Sécurité & Authentification

| Variable | Défaut | Description |
|---|---|---|
| `APP_AUTH_USER` | `admin` | Identifiant de connexion |
| `APP_AUTH_PASSWORD` | *(vide)* | Active l'écran de connexion (cookie session HMAC-SHA256) et Basic Auth API |
| `METRICS_TOKEN` | *(vide)* | Jeton Bearer requis sur `GET /metrics` (`Authorization: Bearer <token>`) |
| `TRUSTED_PROXIES` | *(vide)* | IPs/CIDRs de confiance séparés par virgules (ex. `127.0.0.1,172.16.0.0/12`) |
| `COOKIE_SECURE` | `false` | Force le préfixe `__Host-` et le flag `Secure` sur le cookie de session |
| `PURGE_SESSIONS_ON_STARTUP` | `false` | Purge toutes les sessions SQLite à chaque redémarrage |
| `RATE_LIMIT_RPM` | `120` | Limite globale API par minute et par IP (endpoints lourds plafonnés à `30/min`) |
