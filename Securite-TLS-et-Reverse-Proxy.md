# Sécurité, TLS & Reverse Proxy

## 1. Vérification TLS UniFi et certificat local (`UNIFI_CA_CERT`)

Depuis la `v0.7.2`, la vérification TLS est **active par défaut** (`UNIFI_INSECURE_TLS=false`) pour les appels HTTPS et le flux WebSocket `wss://`.

Si votre contrôleur UniFi utilise un certificat auto-signé ou émis par une CA interne :

1. Exportez le certificat du contrôleur (ou le certificat racine de votre CA interne) au format PEM dans `./data/unifi-ca.pem` :
   ```bash
   openssl s_client -showcerts -connect 192.168.1.1:443 </dev/null 2>/dev/null \
     | openssl x509 -outform PEM > data/unifi-ca.pem
   ```
   *(Assurez-vous que le nom d'hôte ou l'IP dans `UNIFI_URL` figure bien dans les SAN du certificat.)*
2. Renseignez dans `.env` :
   ```dotenv
   UNIFI_INSECURE_TLS=false
   UNIFI_CA_CERT=/data/unifi-ca.pem
   ```
3. Si le certificat auto-signé UniFi ne correspond pas à l'IP locale et que vous assumez le risque sur votre LAN, vous pouvez activer explicitement `UNIFI_INSECURE_TLS=true` (un avertissement sera journalisé au démarrage).

## 2. Authentification & sessions

- **Sessions HMAC-SHA256 :** les jetons aléatoires 256 bits ne sont jamais stockés en clair dans SQLite (`auth_sessions`). Toute modification de `APP_AUTH_PASSWORD` ou `APP_AUTH_USER` invalide immédiatement les sessions existantes au redémarrage.
- **Anti brute-force :** 5 échecs sur 15 minutes depuis une IP déclenchent un verrouillage `HTTP 429` (`Retry-After`), avec délai anti-timing et table bornée à 1000 entrées.
- **Protection CSRF :** cookies `HttpOnly; SameSite=Strict` (préfixe `__Host-` en HTTPS) + vérification de l'en-tête `Origin` / `Referer` sur toutes les méthodes mutantes (`POST`, `PUT`, `PATCH`, `DELETE`).
- **`/api/health` vs `/api/status` :** `/api/health` reste public et minimal (`{"status":"ok"}`) pour le `HEALTHCHECK` Docker ; toutes les informations détaillées sont servies sur `/api/status` (authentifié).

## 3. Déploiement derrière un reverse proxy (Traefik, Nginx, Pangolin…)

Pour que le verrouillage anti brute-force, le rate limiting et le cookie `__Host-` fonctionnent correctement derrière un reverse proxy HTTPS :

1. Déclarez l'IP ou le sous-réseau Docker de votre proxy dans `TRUSTED_PROXIES` (sans cela, `X-Forwarded-For` et `X-Forwarded-Proto` sont ignorés pour empêcher le spoofing).
2. Activez `COOKIE_SECURE=true` si l'accès utilisateur se fait en HTTPS.

Exemple `.env` :

```dotenv
APP_AUTH_USER=admin
APP_AUTH_PASSWORD=mot-de-passe-robuste
METRICS_TOKEN=jeton-prometheus-dedie
TRUSTED_PROXIES=127.0.0.1,172.16.0.0/12
COOKIE_SECURE=true
```

## 4. Vérification d'intégrité de l'image Docker

Les images `linux/amd64` et `linux/arm64` sont publiées avec SBOM SPDX et attestations SLSA signées :

```bash
gh attestation verify oci://ghcr.io/boris22100/compagnon:latest --owner boris22100
```
