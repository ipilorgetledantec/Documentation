# Zabbix Server sur Debian 13 (Trixie)

Sources officielles : [Manuel Zabbix 8.0 - Installation depuis les paquets](https://www.zabbix.com/documentation/current/fr/manual/installation/install_from_packages) · [Prérequis](https://www.zabbix.com/documentation/current/fr/manual/installation/requirements) · [Dépôt officiel Debian](https://repo.zabbix.com/zabbix/8.0/release/debian/) · [Téléchargement](https://www.zabbix.com/download)

## 1. Prérequis

| Ressource | Petit parc (< 100 hôtes) | Parc moyen (plusieurs centaines) |
|---|---|---|
| CPU | 2 cœurs | 4-8 cœurs |
| RAM | 4 Go | 8-16 Go |
| Disque | 20 Go | Selon rétention (~90 octets/valeur + tendances, voir la page Requirements) |

- Debian 13 à jour, IP fixe, nom DNS (ex. `zabbix.domain.tld`).
- Pile : Zabbix Server + frontend PHP + MariaDB + Apache (paquets officiels).
- Ports : 80/443 (UI), 10051/tcp (agent actif), 10050/tcp (agent passif), 161/udp (SNMP).
- Piège connu : les images Debian minimales n'ont pas toujours la locale `en_US.UTF-8`, requise par l'assistant web (`sudo dpkg-reconfigure locales`).

## 2. Installation (Zabbix 8.0, paquets officiels)

```bash
sudo apt update && sudo apt -y full-upgrade

# Dépôt officiel Zabbix 8.0 pour Debian 13 (trixie)
wget https://repo.zabbix.com/zabbix/8.0/release/debian/pool/main/z/zabbix-release/zabbix-release_latest_8.0+debian13_all.deb
sudo dpkg -i zabbix-release_latest_8.0+debian13_all.deb
sudo apt update

# Serveur, frontend, agent
sudo apt install -y zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent mariadb-server
```

> Toujours vérifier le nom exact du paquet *release* sur https://www.zabbix.com/download (le site génère les commandes exactes pour votre combinaison version/OS).

## 3. Base de données

```bash
sudo mysql_secure_installation

sudo mysql -uroot -p
```

```sql
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
CREATE USER 'zabbix'@'localhost' IDENTIFIED BY 'MotDePasseFort!';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
SET GLOBAL log_bin_trust_function_creators = 1;
FLUSH PRIVILEGES;
QUIT;
```

Import du schéma initial :

```bash
zcat /usr/share/zabbix/sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix
sudo mysql -uroot -p -e "SET GLOBAL log_bin_trust_function_creators = 0;"
```

## 4. Configuration du serveur

```bash
sudo nano /etc/zabbix/zabbix_server.conf
# DBPassword=MotDePasseFort!
# éventuellement : DBHost=localhost, DBName=zabbix, DBUser=zabbix
```

Fuseau horaire du frontend dans `/etc/apache2/conf-enabled/zabbix.conf` : `php_value date.timezone Europe/Paris`.

```bash
sudo systemctl restart zabbix-server zabbix-agent apache2
sudo systemctl enable zabbix-server zabbix-agent apache2
```

## 5. Finalisation web

1. Ouvrir `http://<ip>/zabbix` → assistant : prérequis PHP, identifiants DB (zabbix / MotDePasseFort!), nom du serveur.
2. Connexion par défaut : **Admin / zabbix** → changer le mot de passe immédiatement (Users → Admin) et créer des utilisateurs nominatifs (LDAP/SAML si possible).

## 6. Premiers pas de supervision

- **Agents** : `zabbix-agent` ou `zabbix-agent2` sur les hôtes Linux ; agent MSI Windows depuis zabbix.com. Dans l'UI : Data collection → Hosts → Create host + modèle (« Linux by Zabbix agent », « Windows by Zabbix agent »).
- **SNMP** (switches/routeurs) : interface SNMP sur l'hôte + modèle constructeur.
- **Notifications** : Alerts → Media types (E-mail SMTP authentifié) puis Actions → Trigger actions.
- TLS : HTTPS via `certbot --apache` ou certificat interne.

## 7. Bonnes pratiques

- Sauvegarder la base (dump MariaDB) et `/etc/zabbix/`.
- Modèles « Zabbix server health » pour l'auto-surveillance.
- Mises à niveau mineures 8.0.x via apt ; montées de version : suivre [Debian/Ubuntu upgrade](https://www.zabbix.com/documentation/current/fr/manual/installation/upgrade/packages/debian_ubuntu) (serveur, puis proxy/agents).
