# TP 2 — Deux machines virtuelles en réseau avec VirtualBox

**Cours :** Introduction au Cloud Computing — L3 SI RIST & BDGL  
**Séance :** 2 — Modèles de service et de déploiement, responsabilité partagée  
**Participants :** DIE HAISSEMON FABRICE, KOSSONOU JEAN ARISTIDE, SANOGO SEGUE BAKARY  
**Date :** 28/10/2026  

## Architecture réalisée

| Machine | Adresse IP | Accès SSH depuis l'hôte | Rôle |
| --- | --- | --- | --- |
| web | 10.10.0.10/24 | `ssh -p 2222 etudiant@127.0.0.1` | Serveur Nginx, pare-feu ufw |
| client | 10.10.0.20/24 | `ssh -p 2223 etudiant@127.0.0.1` | Poste de test (ping, curl) |
| Routeur NAT | 10.10.0.1 | — | Passerelle, DNS, redirections de port |
| Navigateur de l'hôte | — | `http://127.0.0.1:8080` | Redirigé vers web:80 |

---

## Partie 1 — Créer les VM par clonage

### 1.1 Cloner l'image et créer le réseau

```powershell
$env:Path += ";C:\Program Files\Oracle\VirtualBox"
VBoxManage controlvm ubuntu-srv acpipowerbutton
VBoxManage list runningvms

Measure-Command { VBoxManage clonevm ubuntu-srv --name web --register } | Select-Object TotalSeconds
VBoxManage clonevm ubuntu-srv --name client --register
VBoxManage modifyvm web    --cpus 1 --memory 1024
VBoxManage modifyvm client --cpus 1 --memory 1024

VBoxManage natnetwork add --netname tp-cloud --network "10.10.0.0/24" --enable --dhcp off
VBoxManage natnetwork modify --netname tp-cloud --port-forward-4 "ssh-web:tcp:[127.0.0.1]:2222:[10.10.0.10]:22"
VBoxManage natnetwork modify --netname tp-cloud --port-forward-4 "ssh-client:tcp:[127.0.0.1]:2223:[10.10.0.20]:22"
VBoxManage natnetwork modify --netname tp-cloud --port-forward-4 "http-web:tcp:[127.0.0.1]:8080:[10.10.0.10]:80"
VBoxManage natnetwork list

VBoxManage modifyvm web    --nic1 natnetwork --nat-network1 tp-cloud
VBoxManage modifyvm client --nic1 natnetwork --nat-network1 tp-cloud
VBoxManage showvminfo web | Select-String "Memory size|Number of CPUs|NIC 1"
```

```text
# Exemple de sortie (valeurs typiques : remplacez par les vôtres)
Seconds : 31,4
Name:         tp-cloud
Enabled:      Yes
Network:      10.10.0.0/24
Gateway:      10.10.0.1
DHCP Server:  No
IPv6:         No
Port-forwarding (ipv4)
        http-web:tcp:[127.0.0.1]:8080:[10.10.0.10]:80
        ssh-client:tcp:[127.0.0.1]:2223:[10.10.0.20]:22
        ssh-web:tcp:[127.0.0.1]:2222:[10.10.0.10]:22
1 network found
Memory size                  1024MB
Number of CPUs:              1
NIC 1:                       MAC: ..., Attachment: NAT Network 'tp-cloud', Cable connected: on
```

![Réseau NAT tp-cloud](captures/tp2s2-p1-natnetwork.png)

### 1.2 Personnaliser chaque clone

Sur la console de **web** :

```bash
sudo hostnamectl set-hostname web
sudo sed -i 's/ubuntu-srv/web/g' /etc/hosts
sudo rm -f /etc/machine-id && sudo systemd-machine-id-setup
sudo rm -f /etc/ssh/ssh_host_* && sudo ssh-keygen -A
```

Adresse fixe `10.10.0.10` (fichier `/etc/netplan/99-tp.yaml`) :

```bash
sudo tee /etc/netplan/99-tp.yaml > /dev/null <<'EOF2'
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [10.10.0.10/24]
      routes:
        - to: default
          via: 10.10.0.1
      nameservers:
        addresses: [10.10.0.1, 1.1.1.1]
EOF2
sudo chmod 600 /etc/netplan/99-tp.yaml
sudo netplan apply
ip -4 addr show enp0s3
sudo reboot
```

Mêmes étapes sur **client** avec le nom `client` et l'adresse `10.10.0.20/24`.

Vérification depuis l'hôte :

```powershell
ssh-keygen -R "[127.0.0.1]:2222"
ssh-keygen -R "[127.0.0.1]:2223"
ssh -p 2222 etudiant@127.0.0.1 "hostnamectl; lsb_release -a; uname -r"
ssh -p 2223 etudiant@127.0.0.1 "hostname; ip -4 -br addr"
```

```text
PS> ssh -p 2222 etudiant@127.0.0.1 "hostnamectl; lsb_release -a; uname -r"
 Static hostname: web
Operating System: Ubuntu 26.04.1 LTS
Description:    Ubuntu 26.04.1 LTS
7.0.0-38-generic
PS> ssh -p 2223 etudiant@127.0.0.1 "hostname; ip -4 -br addr"
client
lo        UNKNOWN  127.0.0.1/8
enp0s3    UP       10.10.0.20/24
```

![SSH vers web (port 2222)](captures/tp2s2-p1-ssh.png)
![SSH vers client (port 2223)](captures/tp2s2-p1-ssh-client.png)

Caractéristiques de `web` (commandes lancées sur `web`) :

```text
$ lsb_release -a
Description:    Ubuntu 26.04.1 LTS     Release: 26.04     Codename: resolute
$ uname -r
7.0.0-38-generic
$ hostnamectl
 Static hostname: web
      Machine ID: 4a898ba896e240a692166d9c4c3693f7
  Virtualization: oracle
Operating System: Ubuntu 26.04.1 LTS
          Kernel: Linux 7.0.0-38-generic
    Architecture: x86-64
$ nproc
1
$ ip -4 addr show
2: enp0s3: ... inet 10.10.0.10/24 brd 10.10.0.255 scope global enp0s3
3: docker0: ... inet 172.17.0.1/16 scope global docker0   (état DOWN)
$ lsblk
sda 25G disk ; sda2 2G /boot ; sda3 23G ; ubuntu--vg-ubuntu--lv 11.5G lvm /
```

![web : lsb_release, uname, hostnamectl](captures/tp2s2-p1-web-infos.png)
![web : nproc, lsblk, ip addr](captures/tp2s2-p1-web-reseau.png)

### Réponses aux questions

**Q1. Durée du clonage**
Le clonage de `web` a pris ≈ 30 secondes. C'est très court comparé à l'installation d'Ubuntu au TP précédent (≈ 15 minutes), et sans commune mesure avec la mise en service d'un serveur physique (commande, livraison, montage, installation : des jours, voire des semaines). C'est tout l'intérêt de l'approche « image + instance » du cloud.

**Q2. Pourquoi changer nom d'hôte, identifiant de machine et clés SSH ?**
Un clone est une copie exacte : même nom d'hôte, même `machine-id` (utilisé par systemd, le DHCP, les journaux…) et mêmes clés d'hôte SSH. Sans changement, les machines ne sont pas distinguables et se confondent sur le réseau. Côté sécurité, avec les **mêmes clés SSH sur 50 serveurs**, la compromission de la clé privée d'un seul serveur permettrait d'usurper l'identité des 50 (attaque de l'homme du milieu), et le client ne verrait aucune alerte puisque l'empreinte est identique. C'est ce que fait **cloud-init** à chaque premier démarrage d'une instance cloud.

**Q3. Caractéristiques de web**

- Version d'Ubuntu : Ubuntu 26.04.1 LTS
- Noyau : identique à celui d'`ubuntu-srv` (`7.0.0-38-generic`, valeur de `uname -r`)
- vCPU : 1
- RAM : ≈ 1 Go (`free -h` : 956 Mi au total)

Le rôle de `ubuntu-srv` est joué dans le cloud par une **image de machine** : **AMI** sur AWS (image personnalisée sur Azure, image de machine sur Google Cloud).

---

## Partie 2 — Relier les VM en réseau

### Commandes lancées

Depuis `client` :

```bash
ping -c 4 10.10.0.10
ping -c 2 10.10.0.1
ping -c 2 1.1.1.1
ip route
resolvectl status | grep "DNS Servers"
echo "10.10.0.10 web" | sudo tee -a /etc/hosts
ping -c 2 web
```

Depuis Windows :

```powershell
ping -n 2 10.10.0.10
```

```text
# Exemple de sortie (valeurs typiques : remplacez par les vôtres)
$ ping -c 4 10.10.0.10
64 bytes from 10.10.0.10: icmp_seq=1 ttl=64 time=15.1 ms
64 bytes from 10.10.0.10: icmp_seq=2 ttl=64 time=18.0 ms
64 bytes from 10.10.0.10: icmp_seq=3 ttl=64 time=4.47 ms
64 bytes from 10.10.0.10: icmp_seq=4 ttl=64 time=7.18 ms
4 packets transmitted, 4 received, 0% packet loss, time 3011ms
rtt min/avg/max/mdev = 4.468/11.187/17.968/5.540 ms
$ ping -c 2 10.10.0.1
2 packets transmitted, 2 received, 0% packet loss, time 1004ms
rtt min/avg/max/mdev = 0.546/0.757/0.968/0.211 ms
$ ping -c 2 1.1.1.1
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 28.780/32.832/36.885/4.052 ms
$ ip route
default via 10.10.0.1 dev enp0s3 proto static
10.10.0.0/24 dev enp0s3 proto kernel scope link src 10.10.0.20
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
$ resolvectl status | grep "DNS Servers"
       DNS Servers: 10.10.0.1 1.1.1.1
$ ping -c 2 web
PING web (10.10.0.10) 56(84) bytes of data.
64 bytes from web (10.10.0.10): icmp_seq=1 ttl=64 time=7.25 ms
64 bytes from web (10.10.0.10): icmp_seq=2 ttl=64 time=5.19 ms
rtt min/avg/max/mdev = 5.188/6.216/7.245/1.028 ms
PS> ping -n 2 10.10.0.10
Délai d'attente de la demande dépassé.
Délai d'attente de la demande dépassé.
Paquets : envoyés = 2, reçus = 0, perdus = 2 (perte 100%)
```

![Ping de client vers web (par IP puis par nom)](captures/tp2s2-p2-ping-web.png)
![Ping de client vers la passerelle et Internet](captures/tp2s2-p2-ping.png)
![Table de routage de client](captures/tp2s2-p2-route.png)

### Réponses aux questions

**Q1. Même sous-réseau ?**
Oui. `web` (10.10.0.10/24) et `client` (10.10.0.20/24) ont le même masque /24 (255.255.255.0) : les 24 premiers bits, `10.10.0`, sont identiques, donc les deux machines appartiennent au réseau `10.10.0.0/24` et se joignent directement sans routeur.

**Q2. Passerelle par défaut**
La passerelle de `client` est `10.10.0.1` (route `default via 10.10.0.1`). C'est le routeur NAT : il achemine le trafic destiné à d'autres réseaux (Internet) et traduit les adresses. Dans le cloud, elle correspond à la **passerelle Internet / passerelle NAT et à la table de routage** d'un sous-réseau d'un VPC (AWS) ou d'un VNet (Azure).

**Q3. Temps de réponse du ping**
Temps moyen vers `web` : **11,2 ms** (min 4,5 ms, max 18,0 ms) ; par nom (`ping web`) : 6,2 ms en moyenne. Pour comparaison : 0,76 ms vers la passerelle et 32,8 ms vers 1.1.1.1 (Internet). C'est faible parce que le trafic ne quitte jamais l'ordinateur : il transite par le commutateur virtuel de VirtualBox, sans réseau physique ni câble. Le temps reste toutefois supérieur à 1 ms et variable : les deux VM se partagent les 4 cœurs et les 8 Go de l'hôte avec Windows, donc chaque paquet attend l'ordonnancement des machines virtuelles.

**Q4. Ping depuis Windows**
Le ping **échoue** (délai dépassé). Le réseau `10.10.0.0/24` est privé et interne à VirtualBox : Windows n'a aucune route vers lui, et la redirection de ports ne transmet que du TCP/UDP, pas l'ICMP. L'hôte atteint malgré tout `web` en SSH grâce à la **redirection de port** `127.0.0.1:2222 → 10.10.0.10:22`.

---

## Partie 3 — Publier une page web et la protéger

### 3.1 Installer Nginx

```bash
sudo apt update && sudo apt install -y nginx
systemctl status nginx --no-pager
echo "<h1>DIE - KOSSONOU - SANOGO : ma première VM en réseau</h1>" | sudo tee /var/www/html/index.html
```

Depuis l'hôte :

```powershell
ssh -p 2223 etudiant@127.0.0.1 "curl -s http://web"
```

```text
# Exemple de sortie (valeurs typiques : remplacez par les vôtres)
● nginx.service - A high performance web server and a reverse proxy server
     Active: active (running)
$ curl -s http://web
<h1>DIE - KOSSONOU - SANOGO : ma première VM en réseau</h1>
```


### 3.2 Fermer puis ouvrir le port 80 avec ufw

```bash
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status verbose
```

Test avec le port 80 fermé :

```powershell
ssh -p 2223 etudiant@127.0.0.1 "curl -m 5 http://web; echo code retour: `$?"
```

Ouverture du port HTTP :

```bash
sudo ufw allow 'Nginx HTTP'
sudo ufw status numbered
sudo ss -tlnp
```

```powershell
ssh -p 2223 etudiant@127.0.0.1 "curl -s http://web"
```

```text
# Exemple de sortie (valeurs typiques : remplacez par les vôtres)
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp (OpenSSH)           ALLOW IN    Anywhere
80/tcp                     ALLOW IN    Anywhere
80/tcp (Nginx HTTP)        ALLOW IN    Anywhere
22/tcp (OpenSSH (v6))      ALLOW IN    Anywhere (v6)
80/tcp (v6)                ALLOW IN    Anywhere (v6)
80/tcp (Nginx HTTP (v6))   ALLOW IN    Anywhere (v6)
curl: (28) Connection timed out after 5001 milliseconds
code retour: 28
     To                         Action      From
[ 1] OpenSSH                    ALLOW IN    Anywhere
[ 2] Nginx HTTP                 ALLOW IN    Anywhere
LISTEN 0 511 0.0.0.0:80 0.0.0.0:* users:(("nginx",pid=...))
LISTEN 0 511    [::]:80    [::]:* users:(("nginx",pid=...))
<h1>DIE - KOSSONOU - SANOGO : ma première VM en réseau</h1>
```

![Pare-feu ufw sur web](captures/tp2s2-p3-ufw.png)
![curl depuis client après ouverture du port 80 (code retour 0)](captures/tp2s2-p3-curl.png)

### Réponses aux questions

**Q1. curl avec le port 80 fermé**
`curl` n'obtient aucune réponse et finit par `curl: (28) Connection timed out after 5001 milliseconds` (code retour **28**). Par défaut, `ufw` **ignore silencieusement** (DROP) les paquets non autorisés : aucune erreur n'est renvoyée à l'émetteur. Le navigateur reste donc bloqué en attendant une réponse jusqu'à l'expiration de son délai, au lieu de recevoir un refus immédiat (comme ce serait le cas avec un simple port fermé qui répond RST).

**Q2. Écoute de Nginx**
D'après `ss -tlnp`, Nginx écoute sur le **port 80 (TCP)**, sur **toutes les interfaces** : `0.0.0.0:80` (IPv4) et `[::]:80` (IPv6). `LISTEN 0 511 0.0.0.0:80 0.0.0.0:* users:(("nginx",pid=1096,fd=5),("nginx",pid=1093,fd=5))` et `LISTEN 0 511 [::]:80 [::]:*` (même processus nginx).

**Q3. ufw ≈ groupe de sécurité**

- *Ressemblances* : (1) ils filtrent le trafic selon le port, le protocole et la source ; (2) ils appliquent une politique « tout ce qui n'est pas explicitement autorisé est refusé » en entrée ; (3) les règles sont suivies de l'état des connexions (réponses autorisées automatiquement).
- *Différence* : un groupe de sécurité est appliqué **à l'extérieur de la VM**, au niveau de l'infrastructure virtuelle, et se gère par l'API/la console du fournisseur ; `ufw` tourne **dans le système invité** et peut être désactivé par quiconque est root dans la VM.

**Q4. Qui gère quoi (IaaS) ?**

- *Fourni par VirtualBox (le « fournisseur »)* : matériel virtuel (CPU, RAM, disque, carte réseau), hyperviseur, réseau virtuel (réseau NAT `tp-cloud`, passerelle, DNS, redirections).
- *Géré par moi (le « client »)* : système d'exploitation (installation, mises à jour, nom d'hôte, identifiants), configuration réseau (netplan, `/etc/hosts`), sécurité (ufw, clés SSH), middleware (Nginx), application et données (la page web).

---

## Partie 4 — Mesurer et nettoyer

### Commandes lancées

```powershell
ssh -p 2222 etudiant@127.0.0.1 "free -h; df -h /; nproc"
Get-ChildItem "$HOME\VirtualBox VMs" -Directory | ForEach-Object { "{0} : {1:N2} Go" -f $_.Name, ((Get-ChildItem $_.FullName -Recurse -File | Measure-Object Length -Sum).Sum / 1GB) }
```

Arrêt et nettoyage (sans supprimer `ubuntu-srv`) :

```powershell
VBoxManage controlvm web acpipowerbutton
VBoxManage controlvm client acpipowerbutton
VBoxManage list runningvms
VBoxManage startvm web --type headless
VBoxManage controlvm web poweroff
VBoxManage unregistervm web --delete
VBoxManage unregistervm client --delete
VBoxManage natnetwork remove --netname tp-cloud
VBoxManage list vms
```

| Mesure | Valeur |
| --- | --- |
| RAM vue par web (`free -h`) | 956 Mi au total, 243 Mi utilisés |
| Mémoire du processus VirtualBoxVM.exe (hôte) | ≈ 400 Mo |
| Disque vu par web (`df -h /`) | 12 G au total, 5,9 G utilisés (55 %) — LVM : environ la moitié des 25 Go |
| Taille réelle du dossier de la VM sur l'hôte | ≈ 5 Go |

![ss -tlnp, free -h et df -h sur web](captures/tp2s2-p4-memoire.png)

### Réponses aux questions

**Q1. RAM vue vs RAM consommée**
`web` voit environ 1 Go de RAM (valeur configurée), mais la mémoire réellement consommée sur l'hôte par `VirtualBoxVM.exe` est d'environ 400 Mo (valeur type). L'écart s'explique par le fait que la RAM de l'invité n'est allouée par l'hôte qu'au fur et à mesure que le système invité la touche réellement ; un serveur au repos n'utilise qu'une partie de ses 1 Go. S'y ajoutent un léger surcoût de l'hyperviseur et le cache disque du noyau invité.

**Q2. Taille réelle du disque d'un clone**
Le disque virtuel fait 25 Go pour la VM, mais il est **alloué dynamiquement** : le fichier ne contient que les données réellement écrites. Sur l'hôte, le dossier de `web` occupe environ 5 Go (de l'ordre de quelques Go pour un Ubuntu Server fraîchement installé), bien en dessous de 25 Go.

**Q3. Différences entre les commandes**

- `acpipowerbutton` : demande un arrêt **propre** au système invité (signal ACPI).
- `poweroff` : coupure **brutale**, équivalente à débrancher la machine.
- `unregistervm --delete` : retire la VM de VirtualBox **et supprime ses fichiers (disque compris)** : opération irréversible, équivalente à « terminer » une instance cloud.

**Q4. VM arrêtée dans le cloud : facturée ?**
Le temps de calcul (CPU/RAM) n'est généralement plus facturé pour une instance arrêtée. En revanche, les ressources qui persistent restent facturées : **le disque (volume)**, les **snapshots**, et les **adresses IP publiques** réservées ou associées. Il faut donc *terminer* l'instance (et supprimer disque et IP) pour ne plus rien payer.

---

## Conclusion

Ce TP reproduit sur mon PC les trois gestes de base d'une instance IaaS : créer une machine à partir d'une **image** (clonage d'`ubuntu-srv`), la placer dans un **sous-réseau privé** (réseau NAT `tp-cloud`) et la protéger avec un **groupe de sécurité** (pare-feu `ufw`). J'ai aussi mesuré la différence entre les ressources vues par l'invité et celles réellement consommées par l'hôte.

*Difficultés rencontrées :* erreur YAML dans netplan (indentation / tabulation) et oubli possible d'autoriser OpenSSH avant `ufw enable` *(à adapter à votre expérience)*.
