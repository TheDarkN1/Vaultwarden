# Vaultwarden
Vaultwarden est un gestionaire de mot de passe securiser, 

# Vaultwarden auto-hébergé (Docker Compose)

Gestionnaire de mots de passe [Vaultwarden](https://github.com/dani-garcia/vaultwarden), compatible avec les applications Bitwarden, installé sur une VM Debian sous Proxmox. Accès en HTTPS sur le réseau local.

## Sommaire

- [Architecture](#architecture)
- [Prérequis](#prérequis)
- [1. Installer Docker](#1-installer-docker)
- [2. Créer les fichiers](#2-créer-les-fichiers)
- [3. Démarrer](#3-démarrer)
- [4. Installer le certificat](#4-installer-le-certificat)
- [5. Créer le compte et fermer les inscriptions](#5-créer-le-compte-et-fermer-les-inscriptions)
- [6. Connecter les appareils](#6-connecter-les-appareils)
- [Sauvegarde](#sauvegarde)
- [Restauration](#restauration)
- [Mise à jour](#mise-à-jour)
- [Variante avec nom de domaine](#variante-avec-nom-de-domaine)
- [Dépannage](#dépannage)

## Architecture

```mermaid
flowchart LR
    A[Applications Bitwarden<br/>et navigateur] -->|HTTPS 443| B[Caddy]
    B -->|HTTP interne 80| C[Vaultwarden]
    C --> D[(vw-data)]
```

```text
/opt/vaultwarden/
├── compose.yaml
├── Caddyfile
├── vw-data/         # base de données et pièces jointes
├── caddy-data/      # certificats et clés privées
└── caddy-config/
```

> [!CAUTION]
> Ne publiez jamais `vw-data/`, `caddy-data/` ni les sauvegardes sur GitHub. Si vous versionnez ce dossier, créez d'abord le [`.gitignore`](#fichier-gitignore).

## Prérequis

- Une VM Debian 12 ou 13
- Une IP fixe pour la VM (bail DHCP réservé sur la box)
- Un accès root (`su -`)

> [!IMPORTANT]
> Remplacez `192.168.1.50` par l'IP de votre VM partout dans ce guide.

## 1. Installer Docker

À sauter si `docker compose version` répond déjà.

```bash
apt update && apt install -y ca-certificates curl
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc

tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## 2. Créer les fichiers

```bash
mkdir -p /opt/vaultwarden/vw-data && cd /opt/vaultwarden
chmod 700 vw-data
```

### Fichier `compose.yaml`

```yaml
services:
  vaultwarden:
    image: vaultwarden/server:1.38.0
    container_name: vaultwarden
    restart: unless-stopped
    environment:
      DOMAIN: "https://192.168.1.50"
      SIGNUPS_ALLOWED: "true"   # à passer à false après l'étape 5
      TZ: "Europe/Paris"
    volumes:
      - ./vw-data:/data

  caddy:
    image: caddy:2
    container_name: caddy
    restart: unless-stopped
    depends_on:
      - vaultwarden
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - ./caddy-data:/data
      - ./caddy-config:/config
```

### Fichier `Caddyfile`

```caddyfile
{
    default_sni 192.168.1.50
}

https://192.168.1.50 {
    tls internal
    reverse_proxy vaultwarden:80 {
        header_up X-Real-IP {remote_host}
    }
}
```

### Fichier `.gitignore`

Utile seulement si vous versionnez le dossier.

```gitignore
vw-data/
vw-data.old/
caddy-data/
caddy-config/
caddy-root.crt
*.tar.gz
.env
```

## 3. Démarrer

```bash
cd /opt/vaultwarden
docker compose up -d
docker compose ps
```

## 4. Installer le certificat

Caddy crée sa propre autorité de certification, que vos appareils ne connaissent pas encore. Exportez son certificat :

```bash
docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt ./caddy-root.crt
chmod 644 caddy-root.crt
```

Copiez `caddy-root.crt` sur chaque appareil, puis installez-le :

| Système | Installation |
| --- | --- |
| Windows | Double-clic > Installer > « Autorités de certification racines de confiance » |
| Android | Paramètres > Sécurité > Installer un certificat > Certificat CA |
| iPhone / iPad | Installer le profil, puis l'activer dans Général > Informations > Réglages des certificats |

> [!WARNING]
> Partagez uniquement `caddy-root.crt`. Le dossier `caddy-data/` contient la clé privée de l'autorité.

## 5. Créer le compte et fermer les inscriptions

1. Ouvrez `https://192.168.1.50` et créez votre compte.
2. Fermez les inscriptions :

   ```bash
   sed -i 's/SIGNUPS_ALLOWED: "true"/SIGNUPS_ALLOWED: "false"/' compose.yaml
   docker compose up -d
   ```

3. Activez la double authentification dans les paramètres de sécurité du compte, et gardez le code de récupération hors du coffre.

> [!CAUTION]
> Un mot de passe maître oublié est irrécupérable. Gardez-en une copie papier en lieu sûr.

## 6. Connecter les appareils

1. Installez l'extension ou l'application **Bitwarden** officielle.
2. Sur l'écran de connexion, choisissez « Auto-hébergé ».
3. Entrez `https://192.168.1.50`.

Les mots de passe du navigateur s'importent depuis le coffre web. Supprimez ensuite le fichier CSV exporté, car il est en clair.

## Sauvegarde

Ce script s'exécute chaque jour et garde environ 30 jours d'archives. Vaultwarden est arrêté un court instant pendant la copie.

```bash
cat > /etc/cron.daily/vaultwarden-backup <<'EOF'
#!/bin/sh
umask 077
mkdir -p /opt/vaultwarden-backups
cd /opt/vaultwarden || exit 1
docker compose stop vaultwarden
tar czf "/opt/vaultwarden-backups/vw-$(date +%F).tar.gz" vw-data compose.yaml Caddyfile
docker compose start vaultwarden
find /opt/vaultwarden-backups -name 'vw-*.tar.gz' -mtime +30 -delete
EOF
chmod +x /etc/cron.daily/vaultwarden-backup
```

Testez-le tout de suite :

```bash
/etc/cron.daily/vaultwarden-backup && ls -lh /opt/vaultwarden-backups
```

> [!WARNING]
> Ces archives restent sur la VM. Ajoutez une sauvegarde Proxmox vers un autre disque ou un NAS.

## Restauration

Remplacez `AAAA-MM-JJ` par la date de l'archive. Les données actuelles sont conservées dans `vw-data.old`, qui ne doit pas déjà exister.

```bash
cd /opt/vaultwarden
docker compose down
mv vw-data vw-data.old
tar xzf /opt/vaultwarden-backups/vw-AAAA-MM-JJ.tar.gz vw-data
docker compose up -d
```

## Mise à jour

1. Consultez les [notes de version](https://github.com/dani-garcia/vaultwarden/releases).
2. Lancez une sauvegarde : `/etc/cron.daily/vaultwarden-backup`
3. Changez le numéro de version dans `compose.yaml`.
4. Appliquez :

   ```bash
   docker compose pull && docker compose up -d
   ```

## Variante avec nom de domaine

Le certificat est reconnu partout, donc l'étape 4 devient inutile.

> [!WARNING]
> Le coffre sera exposé sur Internet. Créez votre compte et fermez les inscriptions **avant** d'ouvrir les ports.

1. Faites pointer le domaine vers votre IP publique.
2. Dans `compose.yaml`, mettez `DOMAIN: "https://vault.example.com"`.
3. Remplacez tout le `Caddyfile` par :

   ```caddyfile
   vault.example.com {
       reverse_proxy vaultwarden:80 {
           header_up X-Real-IP {remote_host}
       }
   }
   ```

4. Redirigez les ports 80 et 443 de la box vers la VM.
5. Appliquez :

   ```bash
   docker compose up -d
   docker compose restart caddy
   ```

## Dépannage

| Problème | À vérifier |
| --- | --- |
| Un conteneur ne démarre pas | `docker compose logs vaultwarden` ou `docker compose logs caddy` |
| Port 80 ou 443 déjà utilisé | `ss -tlnp` pour trouver le service en conflit |
| Alerte de certificat | `caddy-root.crt` est installé sur l'appareil (étape 4) |
| L'application ne se connecte pas | L'adresse commence par `https://` et l'appareil est sur le réseau local |
