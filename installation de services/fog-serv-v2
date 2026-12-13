# Serveur FOG sur Debian 13 : installation, capture et déploiement d'images

Documentation basée sur la documentation officielle FOG Project (branche *latest*, 1.6/1.7, mise à jour décembre 2026) et sur des procédures Debian 13 éprouvées.

**Sources principales**

- [Requirements (officiel)](https://docs.fogproject.org/en/latest/installation/server/requirements/)
- [Installer le serveur FOG (officiel, FR)](https://docs.fogproject.org/fr/latest/installation/server/install-fog-server/)
- [Capture an image (officiel)](https://docs.fogproject.org/en/latest/kb/how-tos/capture-an-image/)
- [Deploy an image (officiel)](https://docs.fogproject.org/en/latest/kb/how-tos/deploy-an-image/)
- [Firewall configuration for a FOG server (officiel)](https://docs.fogproject.org/en/latest/kb/how-tos/firewall/)
- [Procédure Debian 13 (D. PIOCH, sept. 2026)](https://dpioch.aristeecampus.org/procedure/installation-de-fog-sur-debian-13/)

---

## 1. Présentation et prérequis matériels

FOG (Free Computer Imaging Solution) permet de capturer l'image d'un poste de référence puis de la redéployer sur d'autres postes par démarrage réseau (PXE/iPXE).

### 1.1 Configuration matérielle du serveur

Seuls deux points sont vraiment contraignants : l'espace disque pour `/images` et une **carte réseau 1 Gbps**.

| Ressource | Minimum conseillé | Remarques |
|---|---|---|
| CPU | 2 cœurs | Plus aide à la compression et au multicast |
| RAM | 2 Go | Plus utile pour multicast / tâches parallèles |
| Réseau | 1 Gbps | Requis |
| Disque `/images` | Selon parc | Voir calcul ci-dessous |
| OS | Debian 8+ (Debian 13 OK) | Debian 12/13 supportés |

**Calcul de l'espace disque** : FOG ne capture que les blocs *utilisés*, compressés. Prévoir :

```
(nombre d'images conservées) × (taille moyenne d'une image) + marge
```

Bonnes pratiques : mettre l'OS et `/images` sur **partitions ou disques séparés** (un magasin d'images plein ne doit pas faire tomber l'OS). `/images` peut être agrandi plus tard en montant un disque plus grand.

**Côté clients à imager** : au moins **512 Mo de RAM** (l'init FOS se décompresse en mémoire).

### 1.2 Prérequis logiciels / réseau

- Debian 13 à jour, **adresse IP fixe** (ou réservation DHCP), pas besoin de pile LAMP préinstallée : l'installeur installe tout (Apache, MariaDB/MySQL, PHP 7.4+, TFTP, FTP, NFS, DHCP optionnel).
- Un accès root (`sudo -i` ou `su -l root` — utiliser `su -l` pour l'environnement complet).
- Décider du mode DHCP :
  - **DHCP existant** (cas courant) : FOG ne fait pas DHCP ; il faudra ajouter les options 66/67 sur le serveur DHCP existant.
  - **FOG sert le DHCP** : seulement si aucun autre DHCP sur le réseau.
- Ports réseau nécessaires (voir section pare-feu §7).

---

## 2. Préparation du serveur Debian 13

```bash
# Passer root avec environnement complet (important : su -l, pas su seul)
su -l root

# Mettre le système à jour
apt-get update && apt-get -y full-upgrade

# Fixer une IP statique (exemple avec /etc/network/interfaces ou systemd-networkd)
# Vérifier hostname et IP :
hostnamectl
ip a

# Installer git (seul prérequis)
apt-get -y install git
```

---

## 3. Installation du serveur FOG

```bash
cd /root
git clone https://github.com/FOGProject/fogproject.git
cd fogproject/bin
./installfog.sh
```

> L'installeur vient d'un clone git de la branche **stable** par défaut (FOG 1.6 / versions mensuelles 1.7.0.x). Pour les mises à jour ultérieures : `git pull` dans `/root/fogproject` puis relancer `./installfog.sh` (ou `bin/updatefog.sh`).

### 3.1 Réponses à l'installeur (cas : DHCP existant sur le réseau)

| Question | Réponse |
|---|---|
| Version (Debian) | Choisir l'option Debian |
| Mode d'installation [N/s] | **N** (serveur normal ; `s` = nœud de stockage) |
| Changer l'interface réseau par défaut ? | N si l'interface proposée est la bonne |
| Adresse du routeur pour le DHCP ? | n (pas de DHCP FOG) |
| Le DHCP doit-il gérer le DNS ? | n |
| Utiliser FOG comme serveur DHCP ? | **n** (DHCP existant) |
| Activer HTTPS ? | n en lab ; oui en production (certificat) |
| Changer le nom d'hôte ? | n |
| Récapitulatif | Valider : installation de plusieurs minutes |

À un moment l'installeur **se met en pause** et demande d'ouvrir l'interface web pour créer/mettre à jour le schéma de base de données :

1. Ouvrir `http://<ip_du_serveur>/fog`
2. Cliquer sur **Install/Update Now**
3. Revenir dans le terminal et appuyer sur Entrée pour terminer l'installation.

### 3.2 Finalisation

```bash
# Vérifier les services
systemctl status apache2
systemctl status tftpd-hpa
systemctl status mariadb   # ou mysql
```

- Connexion web : `http://<ip_du_serveur>/fog` avec le compte par défaut **fog** / **password**.
- **Changer immédiatement le mot de passe** : Web UI → Users → fog. Les identifiants par défaut sont publics.
- Installer le **FOG Client / FOG Agent** sur les postes Windows (téléchargeable en bas de la page d'accueil de la Web UI). Sur FOG 1.6, préférer le FOG Agent. Indiquer l'**IP du serveur** (ou une entrée DNS) lors de l'installation du client, pas « fogserver ».

---

## 4. Configuration DHCP / PXE

### 4.1 Cas 1 : DHCP existant (recommandé)

Sur le serveur DHCP existant (Windows Server, pfSense, box…) :

- **Option 66** (`next-server`) : adresse IP du serveur FOG
- **Option 67** (`filename`) : fichier de démarrage
  - `ipxe.efi` pour les clients **UEFI** 64 bits
  - `undionly.kpxe` pour les clients **BIOS** legacy
  - En cas de parc mixte BIOS/UEFI, voir le guide officiel « Bios and UEFI Co-Existence » (proxy DHCP dnsmasq sur le serveur FOG).

### 4.2 Cas 2 : FOG sert le DHCP

Relancer `./installfog.sh` et répondre **oui** à « Would you like to use the FOG server for DHCP service? » (ou éditer `/opt/fog/.fogsettings` : `dodhcp="y"`, `bmcaddr`, etc. puis réinstaller).

### 4.3 Secure Boot

Par défaut les binaires iPXE ne sont pas signés pour Secure Boot. Deux options : désactiver Secure Boot sur les clients, ou suivre le guide officiel « Moving to Secure Boot » (signature de FOS avec votre propre clé / enrôlement MOK).

---

## 5. Pare-feu (ports à ouvrir)

Si ufw est actif sur le serveur FOG (sinon, nftables/iptables équivalent) :

```bash
# Charger l'aide conntrack TFTP (indispensable pour le PXE)
echo nf_conntrack_tftp > /etc/modules-load.d/fog-conntrack.conf
modprobe nf_conntrack_tftp

ufw allow 80/tcp            # Web UI / images HTTP
ufw allow 443/tcp           # seulement si HTTPS activé
ufw allow 69/udp            # TFTP (boot PXE)
ufw allow 21/tcp            # FTP (gestion des images)
ufw allow 65000:65100/tcp   # FTP passif
ufw allow 2049/tcp          # NFS (montage /images par les clients FOS)
ufw allow 111/tcp           # portmap/rpcbind
ufw allow 111/udp
ufw allow 20048/tcp         # mountd
ufw allow 20048/udp
ufw allow 67/udp            # uniquement si FOG sert le DHCP
ufw allow 63100:63228/udp   # multicast
```

---

## 6. Capturer une image

### 6.1 Préparer le poste de référence (Windows)

1. Installer Windows avec les réglages et logiciels voulus.
2. Installer le **FOG Client/Agent** (il gère renommage, snapins, imprimantes après déploiement). Sur FOG 1.6, installer le FOG Agent et laisser son service actif pendant le sysprep.
3. **Décrypter BitLocker entièrement** et ne pas activer de PIN Windows Hello : FOS refuse une partition chiffrée.
4. Lancer **Sysprep** puis **éteindre** le poste.
5. Brancher en **Ethernet filaire** et configurer le BIOS/UEFI pour démarrer sur le réseau.

### 6.2 Enregistrer le poste dans FOG

1. Démarrer le poste en PXE → menu FOG (le défaut « boot from hard disk » part au bout de 3 s, soyez rapide).
2. Choisir **Quick Registration and Inventory** → le poste est enregistré puis redémarre. L'éteindre.

### 6.3 Créer l'image dans la Web UI

1. **Image Management → Create New Image** : donner un nom, laisser les options par défaut (image disque complet, toutes partitions) → **Add**.
2. **Host Management → List All Hosts** : cliquer sur le poste enregistré, sélectionner l'image créée dans le champ **Host Image**, puis **Update**.
3. Toujours dans la fiche de l'hôte : **Basic Tasks → Capture**, laisser les options, cliquer **Task**.

### 6.4 Lancer la capture

1. Redémarrer le poste en boot réseau : la tâche de capture démarre (partimage/partclone envoie les blocs utilisés, compressés, vers `/images`).
2. Suivre la progression dans **Task Management** de la Web UI.
3. Quand la tâche est finie, l'image est disponible sur le serveur.

> Astuce : pour une capture multcast ou pour capturer sans rebrancher, on peut aussi créer la tâche depuis **Task Management → Create New Task** dans la Web UI.

---

## 7. Déployer une image

### 7.1 Déploiement sur une machine non enregistrée (flux « full registration »)

1. Démarrer la nouvelle machine en PXE → menu FOG → **Perform Full Host Registration and Inventory**.
2. Répondre aux questions :
   - **Hostname** : nom final de la machine.
   - **Image ID** : taper `?` pour lister les images, puis l'ID de l'image à déployer.
   - Host groups / snapins / product key / domaine : `N` (gérable plus tard ; en 1.6 rejoindre un groupe plus tard suffit pour hériter de ses snapins/imprimantes).
   - Primary user / tags : Entrée pour passer.
   - **Deploy image now** : `Y` → une tâche de déploiement est créée.
3. Saisir ses **identifiants FOG** (ceux de la Web UI) pour valider l'enregistrement.
4. La machine redémarre : depuis FOG 1.6.1, le déploiement démarre dans le même boot FOS. Partclone écrit l'image, la machine redémarre sur Windows.

### 7.2 Déploiement sur une machine déjà enregistrée

1. **Host Management** → sélectionner l'hôte → vérifier que la bonne image est associée.
2. **Basic Tasks → Deploy** → **Task**.
3. Redémarrer la machine en PXE : le déploiement démarre automatiquement.

### 7.3 Déploiement en masse

- **Group Management** : créer un groupe, y ajouter des hôtes, lancer une tâche de déploiement de groupe (unicast en série ou **multicast** via Multicast Sessions pour de nombreux postes simultanés).
- Après déploiement, le **FOG Client** sur le poste gère : renommage, jonction domaine (Active Directory), snapins (logiciels), imprimantes.

---

## 8. Bonnes pratiques et pièges connus

- **Changer le mot de passe `fog/password`** dès la première connexion.
- Ne pas rétrograder de dev-branch vers stable sans réflexion (évolutions du schéma de base de données).
- Les postes cibles ont besoin de **512 Mo de RAM minimum** (init.xz en mémoire).
- BitLocker/Hello PIN : à désactiver avant capture.
- RAID Intel en mode RAID : FOS peut ne pas trouver de disque ; passer en AHCI.
- Tailles de secteur : une image capturée sur un disque 512e ne se déploie pas telle quelle sur du 4Kn (« Deploy Refused — Sector Size Mismatch »).
- En cas d'échec d'installation après un déplacement du checkout git, l'installeur affiche la commande de retour : `git -C /root/fogproject reset --hard <commit>` puis `cd /root/fogproject/bin && ./installfog.sh`.
- Journaux utiles : Web UI → **Log Viewer** ; logs système `/var/log/apache2/`, `/var/log/mysql/`.

---

## 9. Références complémentaires (documentation officielle)

- Configuration requise : https://docs.fogproject.org/en/latest/installation/server/requirements/
- Installation du serveur (FR) : https://docs.fogproject.org/fr/latest/installation/server/install-fog-server/
- Options en ligne de commande de l'installeur : https://docs.fogproject.org/fr/latest/installation/server/fog-installer-command-line-options/
- Paramètres DHCP : https://docs.fogproject.org/en/latest/installation/network-setup/dhcp-server-settings/
- Proxy DHCP dnsmasq (BIOS+UEFI) : https://docs.fogproject.org/en/latest/installation/network-setup/proxy-dhcp-with-dnsmasq/
- Pare-feu : https://docs.fogproject.org/en/latest/kb/how-tos/firewall/
- Secure Boot : https://docs.fogproject.org/en/latest/installation/network-setup/moving-to-secure-boot/
- Intégration Active Directory : https://docs.fogproject.org/fr/latest/management/web/active-directory-integration/
