# Graylog (Open) sur Debian 13 (Trixie)

Sources officielles : [Debian Installation: Single Graylog Node](https://go2docs.graylog.org/current/downloading_and_installing_graylog/debian_installation.htm) · [Matrice de compatibilité](https://go2docs.graylog.org/current/downloading_and_installing_graylog/compatibility_matrix.htm) · [Dépôt Graylog](https://packages.graylog2.org/)

## 1. Architecture et prérequis

Déploiement « Core » mono-nœud :
- **MongoDB** : base de configuration (même nœud que Graylog) ;
- **Graylog Data Node** : gère OpenSearch (ingestion/indexation) — **ne pas installer OpenSearch soi-même** ;
- **Graylog Server** : interface + moteur de traitement.

| Ressource | Minimum conseillé |
|---|---|
| CPU | 4 cœurs (8 recommandés) |
| RAM | 8-16 Go (heap OpenSearch ≈ moitié de la RAM, max 31 Go) |
| Disque | **XFS recommandé**, 50 Go+ selon volume de logs |
| OS | Le guide officiel couvre Debian 12 (Bookworm) ; la même procédure s'applique à Debian 13 en utilisant le dépôt MongoDB Bookworm (voir note §2) et le dépôt Graylog commun |

Ports : 9000/tcp (Web + API), 5044 (Beats), 514 udp/tcp (Syslog), 12201 udp/tcp (GELF), 9200 (interne).

```bash
sudo timedatectl set-timezone UTC   # fuseau recommandé pour les logs
sudo apt update && sudo apt -y full-upgrade
sudo apt install -y gnupg curl apt-transport-https
```

## 2. Installer MongoDB

Le dépôt officiel MongoDB de la version 8.0 est publié pour Debian 12 (bookworm) ; il s'utilise tel quel sur trixie (le guide Graylog Debian procède ainsi). Vérifiez dans la [matrice de compatibilité](https://go2docs.graylog.org/current/downloading_and_installing_graylog/compatibility_matrix.htm) la version supportée par votre Graylog avant de monter de version.

```bash
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | \
  sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/debian bookworm/mongodb-org/8.0 main" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
sudo apt update
sudo apt install -y mongodb-org
sudo apt-mark hold mongodb-org          # éviter les montées de version automatiques
sudo systemctl enable --now mongod
```

Mono-nœud : laisser `bindIp: 127.0.0.1` (défaut). Cluster : ajuster `bindIp` dans `/etc/mongod.conf`.

## 3. Installer Graylog Data Node

```bash
wget https://packages.graylog2.org/repo/packages/graylog-7.2-repository_latest.deb
sudo dpkg -i graylog-7.2-repository_latest.deb
sudo apt update
sudo apt install -y graylog-datanode
```

```bash
# vm.max_map_count >= 262144 (requis)
echo 'vm.max_map_count=262144' | sudo tee /etc/sysctl.d/99-graylog-datanode.conf
sudo sysctl --system
```

Générer et configurer `password_secret` (à reporter **aussi** dans graylog.conf) :

```bash
openssl rand -hex 32
sudo nano /etc/graylog/datanode/datanode.conf
#   password_secret = <valeur générée>
#   opensearch_heap = 8g            (moitié de la RAM, à ajouter manuellement)
#   mongodb_uri = mongodb://127.0.0.1:27017/graylog
sudo systemctl enable --now graylog-datanode
```

## 4. Installer Graylog Server

```bash
sudo apt install -y graylog-server     # Graylog Open (Enterprise : graylog-enterprise)
echo -n "VotreMotDePasseRoot" | sha256sum   # -> root_password_sha2
sudo nano /etc/graylog/server/server.conf
#   password_secret = <même valeur que le Data Node>
#   root_password_sha2 = <hash sha256 ci-dessus>
#   root_email = admin@domain.tld
#   root_timezone = UTC
#   http_bind_address = 0.0.0.0:9000
sudo systemctl enable --now graylog-server
```

Ouvrir `http://<ip>:9000` : le **preflight** permet de provisionner le certificat et sélectionner le Data Node, puis de créer le nœud Graylog. Connexion : `admin` / le mot de passe hashé en `root_password_sha2`.

> **Sécurité** : le guide officiel ne configure pas la sécurité. Avant la production : TLS sur le 9000 (ou reverse proxy nginx/Apache en HTTPS), restreindre l'accès réseau, activer l'authentification (locale, LDAP, OIDC).

## 5. Recevoir des logs

- **Inputs** (System → Inputs) :
  - *Syslog UDP* 514 → routeurs/switches/Linux (`*.* @graylog:514` dans rsyslog).
  - *GELF UDP/TCP* 12201 → applications.
  - *Beats* 5044 → Filebeat/Winlogbeat (Windows : canaux Security, System, Application).
- Index sets / rétention : System → Indices (rotation quotidienne, rétention selon disque).
- Alerts : Streams + Event definitions.

## 6. Bonnes pratiques

- Pare-feu : n'exposer que 9000 (derrière HTTPS) et les ports d'ingestion ; MongoDB et OpenSearch restent internes.
- `apt-mark hold` sur mongodb-org et graylog-datanode ; suivre la matrice de compatibilité avant mise à jour.
- Sauvegardes : `mongodump` ; surveiller l'espace disque.
- Superviser Graylog via son API `/api/system` (Zabbix, Wazuh…).
