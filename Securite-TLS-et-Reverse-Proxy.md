# Sécurité, TLS & Reverse Proxy

## 1. Vérification TLS UniFi et certificat local (`UNIFI_CA_CERT`)

Depuis la `v0.7.2`, la vérification TLS est **active par défaut** (`UNIFI_INSECURE_TLS=false`) pour les appels HTTPS et le flux WebSocket `wss://`.

### Pourquoi le certificat par défaut d'UniFi OS échoue

Le certificat auto-signé par défaut (`CN=unifi.local`) ne contient généralement pas l'IP LAN du contrôleur (ex. `192.168.1.1`) dans ses *Subject Alternative Names* (SAN), ce qui provoque :

```text
verify error:num=64:IP address mismatch
```

De plus, `rustls` / `rustls-webpki` exige une séparation propre entre une **CA** (`CA:TRUE`) et un **certificat serveur** (`CA:FALSE`).

### Procédure recommandée : CA locale + certificat serveur dédié

#### Étape 1 — Générer la CA locale et le certificat serveur (hors dépôt Git)

Adaptez l'IP (`192.168.1.1`) et le nom DNS éventuel (`unifi.local`) à votre réseau :

```bash
(
set -euo pipefail
mkdir -p ~/unifi-certs
cd ~/unifi-certs
umask 077

# 1. Autorité de certification (CA) locale
openssl req -x509 -newkey rsa:4096 -nodes -sha256 -days 3650 \
  -keyout ca.key -out ca.crt \
  -subj "/CN=UniFi Local CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign" \
  -addext "subjectKeyIdentifier=hash"

# 2. Clé et demande de certificat (CSR) serveur
openssl req -newkey rsa:2048 -nodes \
  -keyout unifi-server.key -out unifi-server.csr \
  -subj "/CN=unifi.local"

# 3. Extensions feuille compatibles rustls/webpki (remplacer l'IP si nécessaire)
cat <<'EXT' > server.ext
basicConstraints = critical,CA:FALSE
keyUsage = critical,digitalSignature,keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = IP:192.168.1.1,DNS:unifi.local
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer
EXT

# 4. Signature (validité 365 jours) et vérification
openssl x509 -req -sha256 -days 365 \
  -in unifi-server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out unifi-server.crt -extfile server.ext
openssl verify -CAfile ca.crt unifi-server.crt

# 5. Copie du seul certificat public de la CA (jamais ca.key !)
cp ca.crt /home/boris/compagnon/data/unifi-ca.pem
chmod 644 /home/boris/compagnon/data/unifi-ca.pem
)
```

#### Étape 2 — Importer **et activer** le certificat dans UniFi OS

1. Ouvrez l'interface web du contrôleur UniFi et rendez-vous dans **`Settings > Control Plane > Console > Certificates`**.
2. Cliquez sur **`Add New`** et importez :
   - **Certificat** : `~/unifi-certs/unifi-server.crt`
   - **Clé privée** : `~/unifi-certs/unifi-server.key`
3. Enregistrez, puis **activez explicitement** le nouveau certificat dans la liste (*il ne suffit pas de l'importer*).
4. Patientez quelques secondes le temps du rechargement d'UniFi OS.

> Ne copiez jamais `ca.key` dans le dépôt ou dans le conteneur Docker.

#### Étape 3 — Vérifier la chaîne TLS depuis l'hôte

```bash
openssl s_client -connect 192.168.1.1:443 \
  -CAfile /home/boris/compagnon/data/unifi-ca.pem \
  -verify_ip 192.168.1.1 </dev/null 2>&1 \
  | grep -E "depth=|verify error|Verify return code"
```

Résultat attendu :

```text
Verify return code: 0 (ok)
```

*(Si `verify error:num=18:self-signed certificate` ou `num=64:IP address mismatch` apparaît encore, vérifiez que le certificat importé est bien activé dans UniFi OS.)*

#### Étape 4 — Monter la CA dans Docker Compose et configurer `.env`

Si `/data` utilise un **volume nommé Docker**, montez le certificat public sur un chemin dédié en lecture seule (`:ro`) :

```yaml
volumes:
  - compagnon_data:/data
  - ./data/unifi-ca.pem:/certs/unifi-ca.pem:ro
```

Puis dans `.env` :

```dotenv
UNIFI_INSECURE_TLS=false
UNIFI_CA_CERT=/certs/unifi-ca.pem
```

Recréez le conteneur et contrôlez les logs :

```bash
docker compose up -d
docker compose logs --tail=20 unifi-compagnon
```

Vérification : les logs doivent afficher `CA locale UniFi chargée depuis '/certs/unifi-ca.pem' (1 certificat(s))`, suivis de l'établissement de la session Classic API et du flux WebSocket.

### Dépannage rapide

- **`os error 2 (No such file or directory)`** : le chemin `UNIFI_CA_CERT` n'est pas monté dans le conteneur. Vérifiez avec `docker inspect unifi-compagnon --format '{{range .Mounts}}{{.Type}}: {{.Source}} -> {{.Destination}}{{"\n"}}{{end}}'`.
- **Contournement temporaire (LAN maîtrisé)** : si vous ne pouvez pas activer de certificat personnalisé, définissez explicitement `UNIFI_INSECURE_TLS=true` et laissez `UNIFI_CA_CERT=` vide (un avertissement est journalisé au démarrage).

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
