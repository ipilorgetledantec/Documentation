# Wazuh Server (SIEM/XDR) sur Ubuntu 24.04 LTS

Sources officielles : [Quickstart Wazuh 4.14](https://documentation.wazuh.com/current/quickstart.html) · [Installation guide](https://documentation.wazuh.com/current/installation-guide/index.html) · [Requirements](https://documentation.wazuh.com/current/installation-guide/wazuh-indexer/index.html)

## 1. Architecture et prérequis

Wazuh se compose d'un agent universel et de trois composants centraux : **Wazuh server** (manager), **Wazuh indexer** (OpenSearch dérivé) et **Wazuh dashboard**. Le *quickstart* officiel installe les trois sur le même hôte, suffisant jusqu'à **100 endpoints et 90 jours** de données.

| Agents | CPU | RAM | Stockage (90 jours) |
|---|---|---|---|
| 1-25 | 4 vCPU | 8 GiB | 50 GB |
| 26-50 | 8 vCPU | 8 GiB | 100 GB |
| 51-100 | 8 vCPU | 8 GiB | 200 GB |

Au-delà : déploiement distribué (clusters multi-nœuds indexer et server pour la haute disponibilité). OS supportés : Ubuntu 16.04 → 24.04, RHEL, Amazon Linux, etc. (x86_64 ou ARM64).

Ports : 443/tcp (dashboard), 9200/tcp (indexer, interne), 1514/tcp (agents), 1515/tcp (enrôlement agents), 55000/tcp (API).

## 2. Installation tout-en-un (assistant officiel)

```bash
sudo apt update && sudo apt install -y curl

# Assistant Wazuh 4.14 (téléchargé depuis packages.wazuh.com)
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

À la fin, l'assistant affiche les identifiants :

```
INFO: You can access the web interface https://<IP_DASHBOARD>
    User: admin
    Password: <ADMIN_PASSWORD>
INFO: Installation finished.
```

- Ouvrir `https://<ip_du_serveur>` (certificat auto-signé : accepter l'exception ou installer un certificat de confiance).
- Tous les mots de passe (indexer + API) sont dans `wazuh-install-files/wazuh-passwords.txt` de l'archive `wazuh-install-files.tar` :

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

Désinstallation éventuelle : `sudo bash ./wazuh-install.sh -u`.

> **Recommandation officielle** : désactiver le dépôt Wazuh après installation pour éviter des mises à niveau accidentelles, puis mettre à jour de façon maîtrisée :
> ```bash
> sudo sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list && sudo apt update
> ```

## 3. Déployer les agents

- Depuis le dashboard : menu principal → **Deploy new agent** : choisir OS (DEB/RPM/Windows/macOS), saisir l'adresse du serveur Wazuh, nom du groupe → la commande `wazuh-agent` clé en main est générée.
- Exemples :
  - Debian/Ubuntu : `curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --dearmor -o /usr/share/keyrings/wazuh.gpg` puis dépôt + `apt install wazuh-agent` (voir la commande générée par l'UI).
  - Windows : MSI `wazuh-agent_x.x.x.msi` avec `/q WAZUH_MANAGER="<ip>"`.
- Vérifier : dashboard → Agents (statut Active). Si « Never connected » : vérifier 1514/1515/tcp entre agent et serveur.

## 4. Configurations essentielles

- **Collecte Windows** : l'agent collecte par défaut journaux d'événements, processus, clés de registre ; ajuster `ossec.conf` de l'agent si besoin.
- **Intégrations** : VirusTotal, Office 365, AWS/GCP/Azure, sur `ossec.conf` du manager (`/var/ossec/etc/ossec.conf`), puis `systemctl restart wazuh-manager`.
- **Règles personnalisées** : `/var/ossec/etc/rules/local_rules.xml` ; tester avec `wazuh-logtest`.
- **Alertes e-mail** : bloc `<global><email_notification>yes...` + `<alerts><log_alert_level>` dans `ossec.conf`.
- **Rétention** : ILM/policies du Wazuh indexer (dashboard → Stack Management) pour maîtriser le disque.

## 5. Durcissement et exploitation

- Changer immédiatement le mot de passe `admin` (dashboard → Security, ou outil `wazuh-passwords-tool.sh`).
- Restreindre 1514/1515/55000/9200 aux réseaux agents/interne via pare-feu (ufw : `sudo ufw allow 1514,1515/tcp` etc.).
- Sauvegardes : `/var/ossec/etc` (configuration) + snapshots/backup du répertoire de données indexer.
- Passer en HTTPS de confiance : remplacer les certificats du dashboard et de l'API (voir la documentation Certificates).
- Évolutions de version : suivre les release notes 4.x et l'[installation guide](https://documentation.wazuh.com/current/installation-guide/index.html), jamais un `apt upgrade` non maîtrisé (dépôt désactivé).
