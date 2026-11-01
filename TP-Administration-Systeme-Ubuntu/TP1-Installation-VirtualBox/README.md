# TP 1 — Installation de VirtualBox et création d'une VM Ubuntu

**Cours :** Introduction au Cloud Computing — L3 SI RIST & BDGL  
**Séance :** 1 — Découverte de la virtualisation  
**Participants :** DIE HAISSEMON FABRICE, KOSSONOU JEAN ARISTIDE, SANOGO SEGUE BAKARY  
**Date :** 28/10/2026  

---

## Sommaire

1. [Préparer l'hôte et installer VirtualBox](#partie-1--préparer-lhôte-et-installer-virtualbox)
2. [Télécharger et vérifier l'ISO Ubuntu](#partie-2--télécharger-et-vérifier-limage-iso-ubuntu)
3. [Créer et configurer la VM](#partie-3--créer-et-configurer-la-machine-virtuelle)
4. [Installer Ubuntu Server](#partie-4--installer-ubuntu-server)
5. [Premiers pas, réseau et SSH](#partie-5--premiers-pas-réseau-et-accès-ssh)
6. [Instantané, clone et arrêt](#partie-6--instantané-clone-et-arrêt)

---

## Partie 1 — Préparer l'hôte et installer VirtualBox

### Commandes lancées

Vérification de la virtualisation matérielle (Gestionnaire des tâches → Performance → Processeur : *Virtualisation : Activé*).

```powershell
bcdedit /enum | findstr hypervisorlaunchtype
systeminfo | findstr /C:"Hyper-V"
```

Installation de VirtualBox (options par défaut), puis vérification :

```powershell
$env:Path += ";C:\Program Files\Oracle\VirtualBox"
VBoxManage --version
VBoxManage list hostinfo
```

### Sorties

```text
# Exemple de sortie (valeurs typiques : remplacez par les vôtres)
PS> bcdedit /enum | findstr hypervisorlaunchtype
hypervisorlaunchtype    Off
PS> systeminfo | findstr /C:"Hyper-V"
Hyper-V Requirements: Virtualization Enabled In Firmware: Yes
PS> VBoxManage --version
7.2.20r175154
PS> VBoxManage list hostinfo
Host Information:
Processor online count: 8
Processor count: 8
Processor online core count: 4
Processor core count: 4
Processor supports HW virtualization: yes
Processor supports nested paging: yes
Processor#0 description: Intel(R) Core(TM) i5-8350U CPU @ 1.70GHz
Memory size: 8067 MByte
Memory available: 1147 MByte
Operating system: Windows 11
Operating system version: 10.0.26300.9818
```

![VirtualBox installé](captures/tp1-p1-virtualbox.png)

### Réponses aux questions

**Q1. Hyperviseur de type 1 et de type 2 ?**

- **Type 1 (bare-metal)** : l'hyperviseur s'exécute directement sur le matériel, sans système d'exploitation intermédiaire. Il est performant et utilisé en production (datacenters). Exemples : KVM, Xen, VMware ESXi, Microsoft Hyper-V.
- **Type 2 (hébergé)** : l'hyperviseur est une application qui tourne au-dessus d'un système d'exploitation hôte (ici Windows). Il est plus simple à installer mais ajoute une couche, donc un peu moins performant. Exemples : VirtualBox, VMware Workstation.
- **VirtualBox est un hyperviseur de type 2.**
- Hyperviseurs de type 1 utilisés par les fournisseurs cloud : **KVM** (AWS Nitro, Google Cloud), **Xen** (anciennes instances EC2), **Hyper-V** (Microsoft Azure).

**Q2. Pourquoi VT-x / AMD-V est-elle indispensable pour une VM 64 bits ?**
VT-x (Intel) et AMD-V (AMD) sont des extensions du processeur qui permettent d'exécuter le code du système invité directement sur le CPU, avec un mode d'exécution dédié à l'hyperviseur. Sans elles, l'hyperviseur doit émuler ou traduire les instructions privilégiées, ce qui est très lent. VirtualBox exige ces extensions pour proposer des invités 64 bits ; sans elles, seul « Ubuntu (32-bit) » apparaît.

**Q3. Version de VirtualBox et ressources de l'hôte**

- Version installée : 7.2.20 (build r175154)
- Nombre de cœurs de l'hôte : 4 cœurs physiques (8 processeurs logiques) — Intel Core i5-8350U
- RAM de l'hôte : 8067 Mo (≈ 8 Go) ; support de la virtualisation matérielle : oui

---

## Partie 2 — Télécharger et vérifier l'image ISO Ubuntu

### Commandes lancées

```powershell
cd $HOME\Downloads
Get-FileHash .\ubuntu-26.04-live-server-amd64.iso -Algorithm SHA256
Select-String -Path .\SHA256SUMS -Pattern "live-server-amd64"
```

### Sorties

```text
# Exemple de sortie (valeurs typiques : remplacez par les vôtres)
Algorithm       Hash                                                                   Path
---------       ----                                                                   ----
SHA256          <64 caractères hexadécimaux : collez ici votre empreinte>              ...\ubuntu-26.04-live-server-amd64.iso
<64 caractères hexadécimaux : collez ici la ligne de SHA256SUMS> *ubuntu-26.04-live-server-amd64.iso
Taille du fichier ISO : ≈ 2 Go (clic droit → Propriétés)
```

### Réponses aux questions

**Q1. Empreintes identiques ? Pourquoi vérifier ?**
Résultat : identiques (si elles sont différentes, il faut retélécharger l'ISO).
Il faut vérifier l'empreinte pour s'assurer de l'**intégrité** (le téléchargement n'a pas été corrompu) et de l'**authenticité** (le fichier n'a pas été modifié par un tiers, par exemple sur un miroir compromis). Installer une image altérée pourrait introduire une porte dérobée dans le serveur.

**Q2. Ubuntu Desktop vs Ubuntu Server**
Desktop embarque une interface graphique et des applications bureautiques ; Server est en ligne de commande, sans interface graphique. On choisit Server pour le cloud car il consomme moins de RAM, de disque et de CPU, présente une surface d'attaque plus réduite (moins de paquets) et s'administre à distance par SSH.

**Q3. LTS**
*Long Term Support* : version à support prolongé, conçue pour la stabilité en production. Elle reçoit **5 ans** de mises à jour de sécurité standard (jusqu'à 10 ans avec Ubuntu Pro).

---

## Partie 3 — Créer et configurer la machine virtuelle

### Paramètres choisis

| Paramètre | Valeur |
| --- | --- |
| Nom | ubuntu-srv |
| Image ISO | ubuntu-26.04-live-server-amd64.iso |
| Type / version | Linux / Ubuntu (64-bit) |
| Installation sans surveillance | désactivée |
| Mémoire vive | 4096 Mo |
| Processeurs | 3 |
| Disque dur | VDI, 25 Go, alloué dynamiquement |
| Carte réseau 1 | NAT |

Redirection de port ajoutée (Configuration → Réseau → Carte 1 → Avancé → Redirection de ports) :

| Nom | Protocole | IP hôte | Port hôte | IP invité | Port invité |
| --- | --- | --- | --- | --- | --- |
| ssh | TCP | 127.0.0.1 | 2222 | (vide) | 22 |

![Mémoire vive de la VM (4096 Mo)](captures/tp1-p3-parametres.png)
![Processeurs de la VM (3 CPU)](captures/tp1-p3-cpu.png)
![Redirection de ports](captures/tp1-p3-redirection.png)

### Variante en ligne de commande (bonus)

```powershell
$vm  = "ubuntu-srv"
$dir = "$HOME\VirtualBox VMs\$vm"
$iso = "$HOME\Downloads\ubuntu-26.04-live-server-amd64.iso"
VBoxManage createvm --name $vm --ostype Ubuntu_64 --register
VBoxManage modifyvm $vm --cpus 3 --memory 4096 --vram 16 --nic1 nat --natpf1 "ssh,tcp,127.0.0.1,2222,,22"
VBoxManage createmedium disk --filename "$dir\$vm.vdi" --size 25600 --format VDI
VBoxManage storagectl $vm --name SATA --add sata --controller IntelAhci
VBoxManage storageattach $vm --storagectl SATA --port 0 --device 0 --type hdd --medium "$dir\$vm.vdi"
VBoxManage storageattach $vm --storagectl SATA --port 1 --device 0 --type dvddrive --medium $iso
VBoxManage showvminfo $vm
```

### Réponses aux questions

**Q1. Disque alloué dynamiquement vs taille fixe**

- **Dynamique** : le fichier `.vdi` démarre petit et grossit au fur et à mesure que le système écrit des données, jusqu'à la limite de 25 Go. Il économise l'espace disque de l'hôte, au prix d'une légère baisse de performance lors de l'agrandissement.
- **Fixe** : les 25 Go sont réservés immédiatement sur l'hôte, avec des accès un peu plus rapides.
- Taille du `.vdi` juste après création : ≈ 2 Mo (quelques Mo seulement, car il est quasi vide).

**Q2. Pourquoi désactiver l'installation sans surveillance ?**
Pour réaliser nous-mêmes toutes les étapes de l'installateur (clavier, réseau, stockage, utilisateur, OpenSSH) et comprendre les choix effectués, au lieu de laisser VirtualBox appliquer des valeurs automatiques. Cela permet aussi de garantir l'installation du serveur OpenSSH, indispensable pour la suite.

**Q3. NAT et redirection 2222 → 22**
En mode NAT, la VM se trouve dans un réseau privé (10.0.2.0/24) géré par VirtualBox. Elle peut initier des connexions vers l'extérieur, mais aucune connexion entrante n'est possible : l'adresse de la VM n'est pas routable depuis l'hôte. La redirection de ports indique à VirtualBox que tout trafic TCP arrivant sur `127.0.0.1:2222` de l'hôte doit être transmis au port 22 (SSH) de la VM. C'est le même principe qu'une instance cloud placée dans un sous-réseau privé.

---

## Partie 4 — Installer Ubuntu Server

### Choix dans l'installateur

| Écran | Choix |
| --- | --- |
| Langue | Français |
| Mise à jour de l'installateur | Continuer sans mettre à jour |
| Clavier | French (AZERTY) |
| Type d'installation | Ubuntu Server (non minimisé) |
| Réseau | enp0s3 en DHCPv4 — adresse obtenue : 10.0.2.15/24 |
| Proxy / miroir | Par défaut |
| Stockage | Tout le disque, avec LVM |
| Profil | Serveur `ubuntu-srv`, utilisateur `etudiant` |
| Ubuntu Pro | Ignoré |
| SSH | Serveur OpenSSH installé |
| Snaps | Aucun |


### Réponses aux questions

**Q1. Durée de l'installation**
Durée mesurée : ≈ 15 minutes (valeur type). Une instance cloud créée à partir d'une image prête démarre en général en moins d'une minute, car il n'y a plus rien à installer : tout est déjà préparé dans l'image. L'installation manuelle est donc beaucoup plus longue et non reproductible.

**Q2. Adresse IP obtenue sur enp0s3**
Adresse : `10.0.2.15/24`. Elle est attribuée par le **serveur DHCP intégré au moteur NAT de VirtualBox**.

**Q3. Pourquoi installer OpenSSH dès l'installation ?**
Parce qu'un serveur s'administre à distance, sans écran ni clavier. SSH permet une connexion chiffrée, des transferts de fichiers (scp) et l'automatisation. Sur un serveur cloud sans SSH, on ne pourrait plus se connecter pour l'administrer (aucune console physique) : il faudrait passer par une console série du fournisseur ou recréer l'instance.

---

## Partie 5 — Premiers pas, réseau et accès SSH

### Commandes lancées (console de la VM)

```bash
lsb_release -a
uname -r
hostnamectl
nproc
free -h
df -h /
lsblk
ip -4 addr show
ip route
resolvectl status | grep "DNS Servers"
ping -c 3 ubuntu.com
sudo apt update && sudo apt upgrade -y
systemctl status ssh --no-pager
sudo ss -tlnp | grep :22
```

Depuis PowerShell sur l'hôte :

```powershell
ssh -p 2222 etudiant@127.0.0.1
"Bonjour depuis l'hôte" | Out-File -Encoding utf8 bonjour.txt
scp -P 2222 .\bonjour.txt etudiant@127.0.0.1:~
ssh -p 2222 etudiant@127.0.0.1 "cat ~/bonjour.txt"
```

Bonus — connexion par clé :

```powershell
ssh-keygen -t ed25519
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh -p 2222 etudiant@127.0.0.1 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
ssh -p 2222 etudiant@127.0.0.1
```

### Sorties

```text
# Exemple de sortie (valeurs typiques : remplacez par les vôtres)
$ lsb_release -a
Distributor ID: Ubuntu
Description:    Ubuntu 26.04.1 LTS
Release:        26.04
Codename:       resolute
$ uname -r
7.0.0-38-generic
$ hostnamectl
 Static hostname: ubuntu-srv
Operating System: Ubuntu 26.04 LTS
    Virtualization: oracle
      Architecture: x86-64
$ nproc
3
$ free -h
               total        used        free      shared  buff/cache   available
Mem:           3.8Gi       260Mi       3.0Gi       1.0Mi       500Mi       3.5Gi
$ df -h /
Filesystem                         Size  Used Avail Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv   11G  5.8G  5.0G  52% /
$ lsblk
sda                         25G  disk
├─sda1                       1M  part
├─sda2                       2G  part /boot
└─sda3                      23G  part
  └─ubuntu--vg-ubuntu--lv   11G  lvm  /
$ ip -4 addr show
2: enp0s3: ... inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic enp0s3
$ ip route
default via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15
$ resolvectl status | grep "DNS Servers"
       DNS Servers: 10.0.2.3
$ ping -c 3 ubuntu.com
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 38.2/41.5/46.0/3.4 ms
$ systemctl status ssh --no-pager
● ssh.service - OpenBSD Secure Shell server
     Active: active (running)
$ sudo ss -tlnp | grep :22
LISTEN 0 128 0.0.0.0:22 0.0.0.0:* users:(("sshd",pid=...))
LISTEN 0 128    [::]:22    [::]:* users:(("sshd",pid=...))
PS> ssh -p 2222 etudiant@127.0.0.1
The authenticity of host '[127.0.0.1]:2222' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no)? yes
PS> ssh -p 2222 etudiant@127.0.0.1 "cat ~/bonjour.txt"
Bonjour depuis l'hôte
```


### Réponses aux questions

**Q1. IP, masque, passerelle, DNS ; rôle de 10.0.2.2**

| Élément | Valeur |
| --- | --- |
| Adresse IP | 10.0.2.15 |
| Masque | `/24` (255.255.255.0) |
| Passerelle | 10.0.2.2 |
| Serveur DNS | 10.0.2.3 |

La passerelle 10.0.2.2 est le **routeur virtuel du moteur NAT de VirtualBox** (vu depuis la VM, c'est aussi l'hôte). Tout le trafic destiné à Internet passe par elle, et c'est elle qui traduit les adresses.

**Q2. Pourquoi `127.0.0.1:2222` et pas `10.0.2.15:22` ?**
L'adresse 10.0.2.15 est une adresse privée interne au réseau NAT de VirtualBox : l'hôte n'a pas de route vers elle. Seul le port 2222 de l'hôte est redirigé vers le port 22 de la VM, d'où la connexion sur `127.0.0.1:2222`.

**Q3. Message de première connexion SSH (empreinte)**
Il affiche l'**empreinte de la clé publique du serveur** et demande de la confirmer. Elle est ensuite enregistrée dans `known_hosts`. Aux connexions suivantes, SSH vérifie que la clé n'a pas changé, ce qui protège contre une **attaque de l'homme du milieu** (usurpation du serveur).

**Q4. Avantages de l'authentification par clé**

- Beaucoup plus robuste qu'un mot de passe : une clé ed25519 ne se devine pas et ne peut pas être attaquée par force brute.
- Le secret (clé privée) ne circule jamais sur le réseau.
- On peut désactiver totalement l'authentification par mot de passe.
- Pratique et automatisable (scripts, déploiements) sans saisie.

Les fournisseurs cloud l'imposent car les instances exposées sur Internet subissent des tentatives de connexion par force brute en continu, dès leur mise en ligne.

---

## Partie 6 — Instantané, clone et arrêt

### Commandes lancées

```powershell
VBoxManage snapshot ubuntu-srv take apres-installation --description "Ubuntu installé, OpenSSH actif"
VBoxManage snapshot ubuntu-srv list
```

Dans la VM (par SSH) :

```bash
sudo apt install -y htop
touch ~/avant-restauration.txt
sudo poweroff
```

Restauration :

```powershell
VBoxManage snapshot ubuntu-srv restore apres-installation
VBoxManage startvm ubuntu-srv --type headless
ssh -p 2222 etudiant@127.0.0.1 "which htop; ls ~"
```

Clonage :

```powershell
VBoxManage controlvm ubuntu-srv acpipowerbutton
VBoxManage clonevm ubuntu-srv --name ubuntu-clone --register
VBoxManage modifyvm ubuntu-clone --natpf1 delete ssh
VBoxManage modifyvm ubuntu-clone --natpf1 "ssh,tcp,127.0.0.1,2223,,22"
VBoxManage startvm ubuntu-clone --type headless
ssh -p 2223 etudiant@127.0.0.1 "sudo hostnamectl set-hostname ubuntu-clone; hostname"
VBoxManage list runningvms
```

Comparaison de la place occupée, puis suppression du clone (ubuntu-srv conservée) :

```powershell
Get-ChildItem "$HOME\VirtualBox VMs" -Directory | ForEach-Object { "{0} : {1:N2} Go" -f $_.Name, ((Get-ChildItem $_.FullName -Recurse -File | Measure-Object Length -Sum).Sum / 1GB) }
VBoxManage controlvm ubuntu-clone acpipowerbutton
VBoxManage unregistervm ubuntu-clone --delete
```

### Sorties

```text
# Exemple de sortie (valeurs typiques : remplacez par les vôtres)
Name: apres-installation (UUID: ...) *
$ which htop; ls ~
bonjour.txt
(htop et avant-restauration.txt ont disparu ; bonjour.txt, créé avant l'instantané, est conservé)
ubuntu-clone
"ubuntu-clone" {xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx}
ubuntu-srv   : ≈ 5,5 Go
ubuntu-clone : ≈ 5,5 Go   (clone complet : même taille réelle que l'original)
```

![Restauration de l'instantané](captures/tp1-p6-snapshot.png)

### Réponses aux questions

**Q1. Instantané vs clone ; un instantané est-il une sauvegarde ?**

- **Instantané (snapshot)** : photographie de l'état d'une VM à un instant donné, stockée comme disque différentiel *dans la même VM*. Il permet de revenir en arrière rapidement.
- **Clone** : nouvelle VM indépendante, copie complète de l'originale, qui a sa propre existence.
- Un instantané **n'est pas une sauvegarde** : il dépend du disque de base et reste stocké au même endroit. Si le disque ou l'hôte est perdu, l'instantané l'est aussi. Il protège d'une mauvaise manipulation, pas d'une panne matérielle.

**Q2. Équivalents cloud**

- Instantané → **snapshot de disque** (EBS snapshot sur AWS, snapshot de disque sur Azure/GCP).
- Clone → **image** (AMI sur AWS, image personnalisée sur Azure/GCP) à partir de laquelle on lance de nouvelles instances.

**Q3. `acpipowerbutton` vs `poweroff`**

- `acpipowerbutton` envoie un signal ACPI d'appui sur le bouton d'alimentation : le système invité s'éteint **proprement** (services arrêtés, disques synchronisés).
- `poweroff` coupe la VM **brutalement**, comme si on débranchait la prise : risque de corruption de données.

**Q4. Pourquoi le mode headless ?**
Le mode headless démarre la VM sans fenêtre graphique : on économise des ressources et on y accède uniquement par SSH. C'est exactement le fonctionnement d'une instance cloud, qui n'a ni écran ni clavier.

**Q5. Pourquoi changer le port hôte et le nom d'hôte du clone ?**

- Le clone hérite de la règle de redirection `2222 → 22` : deux VM ne peuvent pas écouter sur le même port de l'hôte en même temps, d'où le port 2223.
- Le nom d'hôte (comme l'identifiant de machine et les clés SSH) est copié à l'identique : sans changement, on aurait deux machines indiscernables sur le réseau, ce qui crée de la confusion et des problèmes de sécurité.

---

## Conclusion

Ce TP m'a permis d'installer un hyperviseur de type 2, de créer et configurer une VM Ubuntu Server, d'y accéder en SSH grâce à une redirection de port, puis de manipuler instantanés et clones. J'ai ainsi vu concrètement ce que le cloud IaaS automatise : création d'instance à partir d'une image, réseau privé, accès distant sécurisé.

*Difficultés rencontrées :* aucune majeure ; points d'attention : cocher l'installation d'OpenSSH et ajouter la redirection 2222 → 22 avant la première connexion SSH *(à adapter à votre expérience)*.
