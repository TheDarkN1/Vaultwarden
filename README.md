# 🔐 Vaultwarden

Vaultwarden est un gestionnaire de mots de passe sécurisé, auto-hébergé et compatible avec les applications officielles Bitwarden.

Gestionnaire de mots de passe [Vaultwarden](https://github.com/dani-garcia/vaultwarden), installé sur une VM Debian sous Proxmox avec Docker Compose.

Accès en HTTPS via Pangolin et sur le réseau local.

## 📑 Sommaire

- [🏗️ Architecture](#️-architecture)
- [📋 Prérequis](#-prérequis)
- [1. 🐳 Installer Docker](#1--installer-docker)
- [2. 📁 Créer les fichiers](#2--créer-les-fichiers)
- [3. 🚀 Démarrer Vaultwarden](#3--démarrer-vaultwarden)
- [4. 🔑 Créer le compte et fermer les inscriptions](#4--créer-le-compte-et-fermer-les-inscriptions)
- [5. 📱 Connecter les appareils](#5--connecter-les-appareils)
- [6. 💾 Configurer les sauvegardes](#6--configurer-les-sauvegardes)
- [7. ♻️ Restaurer une sauvegarde](#7-️-restaurer-une-sauvegarde)
- [8. 🔄 Mettre à jour Vaultwarden](#8--mettre-à-jour-vaultwarden)
- [9. 🛠️ Dépannage](#9-️-dépannage)

## 🏗️ Architecture

```mermaid
flowchart LR
    A[Applications Bitwarden<br/>et navigateur] -->|HTTPS 443| B[Pangolin]
    B -->|HTTP interne 80| C[Vaultwarden]
    C --> D[(vw-data)]
```

## 📋 Prérequis

- Une VM Debian fonctionnelle sur Proxmox.
- Docker et Docker Compose.
- Un accès réseau local.
- Pangolin configuré pour l'accès distant en HTTPS.

## 1. 🐳 Installer Docker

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

## 2. 📁 Créer les fichiers

```bash
mkdir -p /opt/vaultwarden/vw-data && cd /opt/vaultwarden
chmod 700 vw-data
```

### 📄 Fichier `compose.yaml`

```yaml
services:
  vaultwarden:
    image: vaultwarden/server:1.38.0
    container_name: vaultwarden
    restart: unless-stopped
    environment:
      DOMAIN: "https://192.168.1.50"
      SIGNUPS_ALLOWED: "true" # À passer à false après la création du compte
      TZ: "Europe/Paris"
    volumes:
      - ./vw-data:/data
```

## 3. 🚀 Démarrer Vaultwarden

```bash
cd /opt/vaultwarden
docker compose up -d
docker compose ps
```

## 4. 🔑 Créer le compte et fermer les inscriptions

1. Ouvrez `https://192.168.1.50` et créez votre compte.

2. Fermez les inscriptions :

```bash
sed -i 's/SIGNUPS_ALLOWED: "true"/SIGNUPS_ALLOWED: "false"/' compose.yaml
docker compose up -d
```

3. Activez la double authentification dans les paramètres de sécurité du compte et conservez le code de récupération hors du coffre.

> [!CAUTION]
> Un mot de passe maître oublié est irrécupérable. Gardez-en une copie papier en lieu sûr.

## 5. 📱 Connecter les appareils

1. Installez l'extension ou l'application officielle **Bitwarden**.
2. Sur l'écran de connexion, choisissez « Auto-hébergé ».
3. Entrez `https://192.168.1.50`.

Les mots de passe du navigateur peuvent être importés depuis le coffre web.

Supprimez ensuite le fichier CSV exporté, car il contient les mots de passe en clair.

## 6. 💾 Configurer les sauvegardes

Ce script s'exécute chaque jour et conserve environ 30 jours d'archives.

Vaultwarden est arrêté momentanément pendant la copie.

```bash
cat > /etc/cron.daily/vaultwarden-backup <<'EOF'
#!/bin/sh
umask 077
mkdir -p /opt/vaultwarden-backups
cd /opt/vaultwarden || exit 1
docker compose stop vaultwarden
tar czf "/opt/vaultwarden-backups/vw-$(date +%F).tar.gz" vw-data compose.yaml
docker compose start vaultwarden
find /opt/vaultwarden-backups -name 'vw-*.tar.gz' -mtime +30 -delete
EOF

chmod +x /etc/cron.daily/vaultwarden-backup
```

### 🧪 Tester la sauvegarde

```bash
/etc/cron.daily/vaultwarden-backup && ls -lh /opt/vaultwarden-backups
```

> [!WARNING]
> Ces archives restent sur la VM. Ajoutez une sauvegarde Proxmox vers un autre disque ou un NAS.

## 7. ♻️ Restaurer une sauvegarde

Remplacez `AAAA-MM-JJ` par la date de l'archive.

Les données actuelles sont conservées dans `vw-data.old`, qui ne doit pas déjà exister.

```bash
cd /opt/vaultwarden
docker compose down
mv vw-data vw-data.old
tar xzf /opt/vaultwarden-backups/vw-AAAA-MM-JJ.tar.gz vw-data
docker compose up -d
```

## 8. 🔄 Mettre à jour Vaultwarden

1. Consultez les [notes de version](https://github.com/dani-garcia/vaultwarden/releases).
2. Lancez une sauvegarde :

```bash
/etc/cron.daily/vaultwarden-backup
```

3. Changez le numéro de version dans `compose.yaml`.
4. Appliquez la mise à jour :

```bash
docker compose pull && docker compose up -d
```

## 9. 🛠️ Dépannage

| ⚠️ Problème | 🔍 À vérifier |
|---|---|
| Un conteneur ne démarre pas | `docker compose logs vaultwarden` |
| L'application ne se connecte pas | Vérifier que l'adresse commence par `https://` |
| Erreur de certificat | Vérifier le certificat HTTPS et sa confiance sur l'appareil |
| Accès distant impossible | Vérifier la configuration du tunnel Pangolin |
