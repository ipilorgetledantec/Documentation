# GLPI 11 sur Debian 13 (Trixie)

Sources officielles : [Installer GLPI sur Ubuntu (Help Center GLPI)](https://help.glpi-project.org/tutorials/fr/procedures/install_glpi) — la procédure est identique sur Debian, seuls les noms de paquets/apt diffèrent légèrement · [Téléchargements](https://glpi-project.org/download)

## 1. Prérequis

### 1.1 Matériel

La documentation officielle GLPI ne publie pas de chiffres matériels fermes (elle liste surtout les prérequis logiciels) ; le dimensionnement dépend surtout du **nombre d'actifs inventoriés** et de l'usage helpdesk. Ordres de grandeur éprouvés :

| Usage | CPU | RAM | Disque |
|---|---|---|---|
| Petit parc (< 1 000 actifs, < 20 techniciens) | 2 vCPU | 4 Go | 20-40 Go |
| Parc moyen (1 000-10 000 actifs) | 4 vCPU | 8 Go | 40-100 Go |
| Grand parc (10 000+ actifs, inventaire agent fréquent) | 8 vCPU | 16 Go | 100 Go+ (la base MariaDB domine) |

La croissance vient essentiellement de la base de données (historique des tickets et des inventaires) : prévoir la marge et purger/archiver via les actions automatiques GLPI.

### 1.2 Logiciels et réseau

- Debian 13 à jour, IP fixe, nom DNS (ex. `glpi.domain.tld`).
- Apache 2, **PHP 8.2+** (Debian 13 fournit PHP 8.4, supporté), **MariaDB 10.6+** (11/11.4 fournie par trixie).
- Ports : 80/443 (UI). Pare-feu : `ufw allow 80,443/tcp` ou équivalent nftables.

## 2. Installation des composants

```bash
sudo apt update && sudo apt -y full-upgrade

sudo apt install -y apache2 libapache2-mod-php \
  php php-{apcu,curl,gd,ldap,mysql,xml,mbstring,bcmath,intl,zip,redis,bz2} \
  php-soap php-cas php-cli php-common
sudo apt install -y mariadb-server
```

> Sous Debian, les extensions PHP sont des paquets `php8.4-*` ; la métapaquette `php-*` les tire automatiquement. `xmlrpc` n'existe plus en paquet séparé sous trixie (intégré), et `apcu` s'installe via `php-apcu`.

## 3. Base de données

```bash
sudo mysql_secure_installation
# mot de passe root, supprimer anonymes/test, interdire root distant

# charger les fuseaux horaires (utile pour GLPI)
mysql_tzinfo_to_sql /usr/share/zoneinfo | sudo mysql mysql
```

```sql
CREATE DATABASE glpi;
CREATE USER 'glpi'@'localhost' IDENTIFIED BY 'MotDePasseFort!';
GRANT ALL PRIVILEGES ON glpi.* TO 'glpi'@'localhost';
GRANT SELECT ON `mysql`.`time_zone_name` TO 'glpi'@'localhost';
FLUSH PRIVILEGES;
```

## 4. Fichiers GLPI (installation *downstream*)

```bash
cd /var/www/html
sudo wget https://github.com/glpi-project/glpi/releases/download/11.0.14/glpi-11.0.14.tgz
sudo tar -xzf glpi-11.0.14.tgz
sudo rm glpi-11.0.14.tgz
```

(Vérifier la dernière version sur https://glpi-project.org/download — GLPI 11.0.x / 12.0.x.)

Hiérarchie recommandée : code en `/var/www/html/glpi` (lecture seule), config en `/etc/glpi`, données en `/var/lib/glpi`, logs en `/var/log/glpi`.

```php
// /var/www/html/glpi/inc/downstream.php
<?php
define('GLPI_CONFIG_DIR', '/etc/glpi/');
if (file_exists(GLPI_CONFIG_DIR . '/local_define.php')) {
  require_once GLPI_CONFIG_DIR . '/local_define.php';
}
```

```php
// /etc/glpi/local_define.php
<?php
define('GLPI_VAR_DIR', '/var/lib/glpi');
define('GLPI_DOC_DIR', GLPI_VAR_DIR);
define('GLPI_CACHE_DIR', GLPI_VAR_DIR . '/_cache');
define('GLPI_CRON_DIR', GLPI_VAR_DIR . '/_cron');
define('GLPI_SESSION_DIR', GLPI_VAR_DIR . '/_sessions');
define('GLPI_TMP_DIR', GLPI_VAR_DIR . '/_tmp');
define('GLPI_UPLOAD_DIR', GLPI_VAR_DIR . '/_uploads');
define('GLPI_INVENTORY_DIR', GLPI_VAR_DIR . '/_inventories');
define('GLPI_LOG_DIR', '/var/log/glpi');
```

```bash
sudo mv /var/www/html/glpi/config /etc/glpi
sudo mv /var/www/html/glpi/files /var/lib/glpi
sudo mv /var/lib/glpi/_log /var/log/glpi
```

## 5. Permissions

```bash
sudo chown -R root:root /var/www/html/glpi
sudo chown -R www-data:www-data /etc/glpi /var/lib/glpi /var/log/glpi
sudo chown -Rf www-data:www-data /var/www/html/glpi/marketplace
sudo find /var/www/html/glpi/ -type f -exec chmod 0644 {} \;
sudo find /var/www/html/glpi/ -type d -exec chmod 0755 {} \;
```

## 6. VirtualHost Apache

`/etc/apache2/sites-available/glpi.conf` :

```apache
<VirtualHost *:80>
    ServerName glpi.domain.tld
    DocumentRoot /var/www/html/glpi/public
    <Directory /var/www/html/glpi/public>
        Require all granted
        RewriteEngine On
        RewriteCond %{HTTP:Authorization} ^(.+)$
        RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteRule ^(.*)$ index.php [QSA,L]
    </Directory>
</VirtualHost>
```

```bash
sudo a2dissite 000-default.conf
sudo a2enmod rewrite
sudo a2ensite glpi.conf
sudo systemctl reload apache2
```

## 7. Installation web

1. Ouvrir `http://glpi.domain.tld` → assistant : licence, vérification des prérequis PHP.
2. Connexion DB : `localhost`, utilisateur `glpi`, mot de passe, base `glpi`.
3. Comptes créés par défaut : `glpi`/`glpi`, `tech`/`tech`, `normal`/`normal`, `post-only`/`postonly` → **changer ou supprimer tous ces comptes immédiatement**.
4. Suivre les recommandations de sécurisation affichées en fin d'installation (répertoire install, etc.).

## 8. Inventaire et intégrations

- **Inventaire natif** : Setup → Inventory ; agents **GLPI Agent** (Linux/Windows/macOS) remontent matériel/logiciels — plus besoin de FusionInventory.
- GLPI Agent : https://glpi-agent.glpi-project.org ; déploiement en GPO/MSI côté Windows. Le lien est naturel avec **FOG** (imagerie) et l'inventaire GLPI.
- Plugins : Marketplace intégré.
- CRON : `php /var/www/html/glpi/front/cron.php` en cron système pour les gros volumes.
- HTTPS : `certbot --apache -d glpi.domain.tld`.
- Sauvegardes : dump MariaDB + `/etc/glpi` et `/var/lib/glpi` (documents).
