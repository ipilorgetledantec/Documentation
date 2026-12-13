# Veeam Backup & Replication v13 : serveur de backup et composants Ubuntu

Sources officielles : [Backup Server - System requirements (Veeam Help Center, v13)](https://helpcenter.veeam.com/docs/vbr/userguide/system_requirements_backup_server.html) · [Veeam system requirements](https://www.veeam.com/fr/products/veeam-data-platform/system-requirements.html)

## 1. Point clé : où tourne le serveur de backup ?

- Le **serveur de backup Windows** reste le déploiement classique de Veeam B&R (Windows Server 2019/2022/2025).
- Depuis **Veeam B&R v13**, il existe un **serveur de backup Linux : le *Veeam Software Appliance*** — une image ISO autonome (Rocky Linux base, FIPS 140-3), pas une installation sur Ubuntu. Si vous voulez un serveur de backup « Linux », on utilise cette appliance ; **Ubuntu n'est pas un OS supporté pour le serveur de backup lui-même**.
- En revanche, les machines **Ubuntu sont pleinement supportées** comme : *backup repository*, *proxy Linux*, cible Hardened Repository, et protégées par l'agent Veeam.

Deux scénarios sont documentés ci-dessous.

## 2. Scénario A : serveur de backup Windows (déploiement standard)

### 2.1 Configuration matérielle et logicielle

| Ressource | Minimum |
|---|---|
| CPU | 8 cœurs (voir la page officielle pour le détail Windows) |
| RAM | 16 Go min (20 Go recommandés) + ~500 Mo par job concurrent |
| Disque | OS + configuration DB + catalogue ; dimensionner selon le nombre de workloads |
| Réseau | 1 Gbps+ local ; WAN supporté pour réplication distante |

- OS : Windows Server (voir la page *Backup Server requirements* pour les versions exactes de la v13).
- SQL : SQL Server Express installé automatiquement (SQL Server standard recommandé pour les gros environnements).
- Ports principaux : 9392 (console/UI), 3389 (RDP), 3389/443 vers vCenter/ESXi, 6160-6162 (services), 2500-3300 (transferts de données par défaut).

### 2.2 Installation

1. Télécharger l'ISO depuis veeam.com (compte gratuit requis) et monter l'ISO.
2. Lancer `Setup.exe` → **Veeam Backup & Replication Install**.
3. Accepter la licence, laisser l'installeur déployer .NET/SQL Express, définir :
   - Répertoire d'installation et du cache.
   - Compte de service : `NT AUTHORITY\SYSTEM` par défaut ou compte de service dédié (recommandé).
   - Base de configuration : Express par défaut ou instance SQL existante.
   - Port de la console : 9392.
4. Cocher les composants optionnels (Veeam Backup Enterprise Manager, Cloud Connect si souscrits).
5. Ajouter les clés de licence (Community Edition gratuite : jusqu'à 10 workloads) via Main Menu → License.

### 2.3 Premiers pas dans la console

1. **Backup Infrastructure** → ajouter :
   - *vCenter/ESXi* (hyperviseurs VMware) ou *Hyper-V hosts*.
   - *Backup Proxies* (VM Windows/Linux avec rôle proxy).
   - *Backup Repositories* (partage SMB/NFS, disque local, ou Hardened Repository Linux).
2. **Home** → *Backup Job* : sélectionner les VM, le dépôt, la rétention, la planification ; activer les options application-aware processing (VSS pour SQL/Exchange/AD) et l'intégration guests.
3. **Copies** : *Backup Copy Job* vers un second site/objet storage (règle 3-2-1).

## 3. Scénario B : serveur de backup Linux — Veeam Software Appliance (v13)

### 3.1 Configuration matérielle

| Élément | Minimum | Recommandé |
|---|---|---|
| CPU | x86-64, 8 cœurs (6 cœurs/16 Go si ≤ 5 workloads) | Selon parc |
| RAM | 16 Go (+500 Mo/job concurrent) | 20 Go |
| Disque 1 (système) | 240 GB | 480 GB SSD (petit parc), 960 GB SSD (parc moyen), multi-TB SSD (grand parc) |
| Disque 2 (catalogue + backups) | 240 GB | Selon besoins de stockage |
| Réseau | 1 Gbps local, 1 Mbps+ WAN | RAID avec cache batterie/condensateur recommandé |

- Les disques additionnels sont automatiquement intégrés au volume LVM du disque 2. Post-déploiement : FC/iSCSI/multipathing peuvent être ajoutés.
- OS : **Veeam JeOS** (basé sur Rocky Linux CIQ Pro) — matériel compatible RHEL 9.6 attendu.

### 3.2 Déploiement

1. Télécharger l'ISO (ou OVA/VM Hyper-V/image Marketplace) depuis veeam.com.
2. Boot sur l'ISO → l'installeur partitionne (Disk 1 système, Disk 2 données), configure réseau, mot de passe admin et interface de gestion web.
3. Accéder à la console de gestion web du serveur pour installer la licence et ajouter l'instance à la console Veeam.
4. Les jobs se créent depuis la console Veeam Backup & Replication (Windows) qui pilote le serveur appliance.

### 3.3 Composants Ubuntu supportés autour du serveur

- **Backup repository Ubuntu** : installer Veeam B&R v13 → *Backup Infrastructure → Backup Repositories → Add repository → Direct attached storage/Linux* ; l'assistant pousse le paquet `veeammountservice`/transport via SSH (compte avec élévation sudo).
- **Hardened Repository Linux** (immuable, 3-2-1-1-0) : machine Ubuntu/RHEL avec XFS + `chattr +i` géré par Veeam ; à ajouter via l'assistant Hardened Repository.
- **Linux proxy** : rôle de proxy transport sur une VM Ubuntu (Backup Infrastructure → Backup Proxies → Add Linux).
- **Protection d'Ubuntu en tant que workload** : agents Veeam (*Protection Group → Individual computers*) ou backup via snapshot si l'Ubuntu est une VM VMware/Hyper-V.

## 4. Bonnes pratiques

- Règle **3-2-1-1-0** : 3 copies, 2 supports, 1 hors site, 1 immuable/offline, 0 erreur vérifiée (SureBackup / vérification par boot sandbox).
- Séparer le serveur de backup du stockage de backups ; jamais de backups stockés sur le serveur lui-même.
- Sauvegarder la **configuration** du serveur Veeam (Main Menu → Configuration Backup, cible dédiée).
- Chiffrer les backups (mot de passe de chiffrement + perte = perte des données, à conserver en lieu sûr).
- Journaux : console Veeam → *Statistics/Logs* ; Linux appliance : `/var/log/VeeamBackup/`.
- Mettre à niveau via les *updates cumulatifs* officiels ; lire les release notes v13 avant upgrade.
