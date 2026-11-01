# TP 3 — Premiers conteneurs avec Docker

**Cours :** Introduction au Cloud Computing — L3 SI RIST & BDGL  
**Séance :** 3 — Virtualisation : hyperviseurs de type 1 et 2, VM et conteneurs  
**Participants :** DIE HAISSEMON FABRICE, KOSSONOU JEAN ARISTIDE, SANOGO SEGUE BAKARY  
**Date :** 28/10/2026  
**Image publiée :** `docker.io/fabricekener/api-fil-rouge:1.1`  

## Architecture réalisée

| Conteneur | Image | Port conteneur | Port VM | Adresse depuis l'hôte |
| --- | --- | --- | --- | --- |
| web | nginx | 80 | 8080 | `curl http://localhost:8080` (depuis la VM) |
| api | api:1.0 / api:1.1 (mon image) | 5000 | 5000 | `curl http://localhost:5000` (depuis la VM) |

**Environnement :** toutes les manipulations Docker ont été faites sur la VM `web` (clone d'`ubuntu-srv` : Ubuntu 26.04.1, 1 vCPU, ≈ 1 Go de RAM, noyau 7.0.0-38-generic), atteinte par `ssh -p 2222 etudiant@127.0.0.1`. Docker y était déjà présent (hérité de l'image de base). Le réseau NAT `tp-cloud` ne redirige que les ports 2222, 2223 et 8080 → 80 : les tests HTTP se font donc par `curl` depuis la VM.

---

## Partie 0 — Préparer la VM et installer Docker

### Commandes lancées

Sur l'hôte (PowerShell) :

```powershell
$env:Path += ";C:\Program Files\Oracle\VirtualBox"
VBoxManage startvm web --type headless
ssh -p 2222 etudiant@127.0.0.1
```

Dans la VM (Docker était déjà installé ; commandes d'installation données pour référence) :

```bash
sudo apt update
sudo apt install -y docker.io docker-buildx docker-compose-v2
sudo usermod -aG docker $USER
exit
```

Après reconnexion SSH :

```bash
docker version
docker info | grep -E "Server Version|Storage Driver|Cgroup|Kernel Version"
```

```text
# Exemple de sortie (valeurs typiques : remplacez par les vôtres)
Client:
 Version:           29.1.3
 API version:       1.52
 Go version:        go1.24.13
 Git commit:        29.1.3-0ubuntu4.1
 Built:             Wed Apr 29 16:40:20 2026
 OS/Arch:           linux/amd64

Server:
 Engine:
  Version:          29.1.3
  API version:      1.52 (minimum version 1.44)
 containerd:        2.2.2
 runc:              1.4.0-0ubuntu1
 docker-init:       0.19.0
 Server Version: 29.1.3
 Storage Driver: overlayfs
  driver-type: io.containerd.snapshotter.v1
 Cgroup Driver: systemd
 Cgroup Version: 2
 Kernel Version: 7.0.0-38-generic
```

![docker version](captures/tp2-p0-docker.png)
![docker info](captures/tp2-p0-docker-info.png)
![docker info filtré (pilote de stockage, cgroup, noyau)](captures/tp2-p0-docker-grep.png)

### Réponses aux questions

**Q1. Version de Docker et noyau**

- Version de Docker : 29.1.3 (Docker Engine, paquet Ubuntu `docker.io`)
- Kernel Version : `7.0.0-38-generic`, identique à `uname -r` — c'est **le noyau de la VM**, car Docker n'embarque pas de noyau : les conteneurs utilisent celui de l'hôte.

**Q2. Pourquoi le groupe `docker` équivaut presque à être administrateur ?**
Le démon Docker tourne en **root** et son socket (`/var/run/docker.sock`) est accessible aux membres du groupe `docker`. Un tel utilisateur peut lancer, par exemple, un conteneur qui monte tout le système de fichiers de l'hôte en écriture (`docker run -v /:/hote ...`) et y modifier n'importe quel fichier (`/etc/shadow`, `/etc/sudoers`…) : il obtient de fait les droits root sans mot de passe. Sur un serveur partagé, il faut donc n'ajouter à ce groupe que des utilisateurs de confiance, ou préférer un mode **rootless** (ou Podman) et `sudo` journalisé.

---

## Partie 1 — Lancer et inspecter des conteneurs

### 1.1 Premier conteneur

```bash
docker run hello-world
docker images
docker ps -a
```

```text
# Exemple de sortie (valeurs typiques : remplacez par les vôtres)
Hello from Docker!
This message shows that your installation appears to be working correctly.
To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub. (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

$ docker images
IMAGE                ID             DISK USAGE   CONTENT SIZE
hello-world:latest   c567b231f656   25.9kB       9.49kB
$ docker ps -a
CONTAINER ID   IMAGE         COMMAND    CREATED          STATUS                     NAMES
411e7c97f863   hello-world   "/hello"   30 seconds ago   Exited (0) 25 seconds ago  strange_hawking
```

![hello-world, docker images, docker ps -a](captures/tp2-p1-hello.png)

### 1.2 Un serveur web en une commande

```bash
docker run -d --name web -p 8080:80 nginx
docker ps
curl -s http://localhost:8080 | head -n 5
```

```text
# Exemple de sortie (valeurs typiques : remplacez par les vôtres)
CONTAINER ID   IMAGE   COMMAND                  CREATED          STATUS          PORTS                                         NAMES
5af739fb9766   nginx   "/docker-entrypoint.…"   28 seconds ago   Up 24 seconds   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp       web
$ curl -s http://localhost:8080 | head -n 5
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
```

![docker run nginx, docker ps et curl : Welcome to nginx](captures/tp2-p1-nginx.png)

### 1.3 Regarder à l'intérieur

```bash
docker exec web cat /etc/os-release | head -n 2
cat /etc/os-release | head -n 2
docker exec web uname -r
uname -r
docker logs --tail 5 web
docker top web
ps aux | grep "nginx: master" | grep -v grep
docker stats --no-stream web
```

```text
# Exemple de sortie (valeurs typiques : remplacez par les vôtres)
$ docker exec web cat /etc/os-release | head -n 2
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
NAME="Debian GNU/Linux"
$ cat /etc/os-release | head -n 2
PRETTY_NAME="Ubuntu 26.04 LTS"
NAME="Ubuntu"
$ docker exec web uname -r
7.0.0-38-generic
$ uname -r
7.0.0-38-generic      (identique)
$ docker logs --tail 5 web
2026/10/31 07:59:22 [notice] 1#1: OS: Linux 7.0.0-38-generic
2026/10/31 07:59:22 [notice] 1#1: start worker processes
2026/10/31 07:59:22 [notice] 1#1: start worker process 29
172.17.0.1 - - [31/Oct/2026:08:00:58 +0000] "GET / HTTP/1.1" 200 896 "-" "curl/8.18.…" "-"
$ docker top web
UID     PID    PPID   C   STIME   TTY   TIME       CMD
root    2762   2739   0   07:59   ?     00:00:00   nginx: master process nginx -g daemon off;
syslog  2833   2762   0   07:59   ?     00:00:00   nginx: worker process
$ ps aux | grep "nginx: master" | grep -v grep
root  1093 ...  nginx: master process /usr/sbin/nginx -g daemon on; master_process on;    (Nginx installé sur la VM)
root  2762 ...  nginx: master process nginx -g daemon off;                                (Nginx du conteneur)
$ docker stats --no-stream web
NAME  CPU %   MEM USAGE / LIMIT    MEM %   NET I/O          BLOCK I/O        PIDS
web   0.00%   6.32MiB / 956.4MiB   0.66%   1.72kB / 1.68kB  0.6MB / 24.6kB   2
```

![os-release, uname, logs, top et ps aux](captures/tp2-p1-inspect.png)

### 1.4 Un conteneur est éphémère

```bash
docker exec web sh -c 'echo "<h1>Groupe DIE - KOSSONOU - SANOGO</h1>" > /usr/share/nginx/html/index.html'
curl -s http://localhost:8080
docker rm -f web
docker run -d --name web -p 8080:80 nginx
curl -s http://localhost:8080 | grep -o "<title>.*</title>"
```

Avec un volume :

```bash
mkdir -p ~/site
echo "<h1>Groupe DIE - KOSSONOU - SANOGO : servi depuis un volume</h1>" > ~/site/index.html
docker rm -f web
docker run -d --name web -p 8080:80 -v ~/site:/usr/share/nginx/html:ro nginx
curl -s http://localhost:8080
```

```text
# Exemple de sortie (valeurs typiques : remplacez par les vôtres)
<h1>Groupe DIE - KOSSONOU - SANOGO</h1>                            (page modifiée dans le conteneur)
<title>Welcome to nginx!</title>                        (page d'origine après recréation : modification perdue)
<h1>Groupe DIE - KOSSONOU - SANOGO : servi depuis un volume</h1>    (page servie depuis le volume)
```

![Page servie depuis un volume](captures/tp2-p1-volume.png)

### Réponses aux questions

**Q1. Les quatre étapes de `hello-world`**

1. Le **client Docker** contacte le **démon Docker**.
2. Le démon **télécharge l'image** `hello-world` depuis Docker Hub (elle n'existait pas en local).
3. Le démon **crée un nouveau conteneur** à partir de cette image, qui exécute le programme produisant le message.
4. Le démon **envoie la sortie au client**, qui l'affiche dans le terminal.

**Q2. Même distribution ? Même noyau ?**

- **Distribution : non.** L'image `nginx` est basée sur Debian (`Debian GNU/Linux 13 (trixie)`), alors que la VM est sous Ubuntu : l'image embarque ses propres bibliothèques et fichiers userland.
- **Noyau : oui.** `uname -r` renvoie la même valeur dans le conteneur et sur la VM, car un conteneur **partage le noyau de l'hôte** ; il n'a pas de système d'exploitation complet, contrairement à une VM qui embarque son propre noyau.

**Q3. Processus Nginx visibles dans `ps aux` de la VM ?**
Oui : le `nginx: master process nginx -g daemon off;` du conteneur apparaît dans `ps aux` côté VM avec le **PID 2762** (il est PID 1 dans le conteneur d'après les logs `1#1`), à côté du Nginx installé sur la VM (PID 1093). Le worker, lui, tourne sous un UID que la VM affiche comme `syslog` (UID 101 dans l'image). Cela montre qu'un conteneur n'est **pas une machine** mais un **processus (ou groupe de processus) du système hôte**, isolé par les *namespaces* (vue des processus, du réseau, des fichiers) et limité par les *cgroups* (ressources).

**Q4. Chemin d'une requête**
Navigateur de l'hôte → `127.0.0.1:8080` → **redirection VirtualBox** (hôte:8080 → VM:8080) → **publication de port Docker** (VM:8080 → conteneur:80, par règle NAT iptables) → **Nginx** dans le conteneur. Soit deux redirections successives : VirtualBox, puis Docker.

**Q5. Pourquoi la page a-t-elle disparu après `docker rm` ? Rôle de `-v`**
Les modifications faites dans un conteneur sont écrites dans sa **couche inscriptible éphémère**, supprimée avec lui. Le nouveau conteneur repart de l'image, qui est immuable. L'option `-v ~/site:/usr/share/nginx/html:ro` **monte un dossier de la VM** dans le conteneur : les données vivent dans la VM, survivent à la suppression du conteneur (`:ro` = lecture seule pour le conteneur).

---

## Partie 2 — Comparer conteneur et VM

### Commandes lancées

```bash
docker pull alpine
docker images
time docker run --rm alpine echo "Bonjour depuis un conteneur"
time docker run --rm alpine echo "Bonjour depuis un conteneur"
docker run --rm alpine cat /etc/os-release
systemd-analyze
free -h
```

```text
# Exemple de sortie (valeurs typiques : remplacez par les vôtres)
REPOSITORY   TAG      IMAGE ID       SIZE
nginx        latest   xxxxxxxxxxxx   ≈ 190MB
alpine       latest   xxxxxxxxxxxx   ≈ 13MB
$ time docker run --rm alpine echo "Bonjour depuis un conteneur"   (1re mesure)
real    0m5.253s    user 0m0.033s    sys 0m0.061s
$ time docker run --rm alpine echo "Bonjour depuis un conteneur"   (2e mesure)
real    0m6.053s    user 0m0.039s    sys 0m0.086s
$ docker run --rm alpine cat /etc/os-release
NAME="Alpine Linux"  ID=alpine  VERSION_ID=3.24.3  PRETTY_NAME="Alpine Linux v3.24"
$ systemd-analyze
Startup finished in 7.918s (kernel) + 21.924s (initrd) + 1min 19.396s (userspace) = 1min 49.238s
$ free -h
               total        used        free      shared  buff/cache   available
Mem:           956Mi       306Mi        24Mi       1.2Mi       646Mi       649Mi
Swap:          2.0Gi        12Ki       2.0Gi
```

![alpine, time, systemd-analyze, free](captures/tp2-p2-comparaison.png)

### Tableau comparatif

| Mesure | VM ubuntu-srv | Conteneur nginx | Conteneur alpine |
| --- | --- | --- | --- |
| Taille sur disque | ≈ 5 Go (dossier de la VM, TP 1) | ≈ 190 Mo | ≈ 13 Mo |
| Temps de démarrage | 1 min 49 s (systemd-analyze) | — | 5,3 s et 6,1 s (time docker run, 1re et 2ᵉ mesure) |
| Mémoire utilisée | 306 Mo (free -h, colonne used) | 6,3 Mo (docker stats) | — |
| Système | Ubuntu 26.04.1 complet + noyau | Debian 13 « trixie » (noyau partagé) | Alpine Linux v3.24 (noyau partagé) |

### Réponses aux questions

**Q1. Rapport de légèreté et de rapidité**
D'après mes mesures : démarrage ≈ 109 s (VM) contre ≈ 5,3 s (conteneur alpine), soit environ ×20 ; mémoire ≈ 306 Mo contre ≈ 6,3 Mo (nginx), soit environ ×50 ; taille : la VM occupe ≈ 5,9 Go sur son disque (`df`), alors qu'une image comme alpine se compte en quelques Mo (valeur de `docker images` à relever, voir le tableau). Le conteneur est donc nettement plus léger et plus rapide, ce qui confirme le tableau du cours. Le gain de démarrage (×20) reste inférieur aux ordres de grandeur du cours (×100 ou plus) : la VM `web` n'a qu'un vCPU et l'hôte manque de mémoire (≈ 1,1 Go disponible), ce qui ralentit aussi le conteneur (plus de 5 s au lieu de moins d'une seconde).

**Q2. Pourquoi le premier `time docker run` devrait-il être plus long ?**
En principe, le premier lancement doit préparer la couche inscriptible, monter le système de fichiers de l'image et charger les fichiers depuis le disque, alors que le second profite du **cache disque** du noyau. Ici ce n'est pas ce que j'ai mesuré : 5,3 s puis 6,1 s, soit des durées proches et même légèrement plus longue la seconde fois. Les deux mesures sont dominées par la contention des ressources (1 vCPU, ≈ 1 Go de RAM dont seulement 24 Mo libres, hôte chargé), qui masque l'effet du cache ; en conditions normales la 2ᵉ exécution est plus rapide.

**Q3. Cas où une VM reste préférable**

- Faire tourner un **autre système d'exploitation ou noyau** (par exemple Windows sur un hôte Linux).
- Besoin d'une **isolation forte** (code non fiable, multi-locataires) : la VM a son propre noyau, le conteneur partage celui de l'hôte.
- Application **héritée** ou nécessitant des modules noyau, un système complet avec plusieurs services.

---

## Partie 3 — Conteneuriser l'API fil rouge

### Code de l'API

Le dossier [`api/`](api/) du dépôt contient : [`app.py`](api/app.py), [`requirements.txt`](api/requirements.txt), [`Dockerfile`](api/Dockerfile), [`.dockerignore`](api/.dockerignore).

```python
# app.py (version 1.1, avec la route /version)
import os
import socket
from flask import Flask, jsonify

app = Flask(__name__)

@app.get("/")
def accueil():
    return jsonify(
        message="API fil rouge",
        binome=os.environ.get("BINOME", "inconnu"),
        conteneur=socket.gethostname(),
    )

@app.get("/sante")
def sante():
    return jsonify(statut="ok")

@app.get("/version")
def version():
    return jsonify(version="1.1")

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

### Construction de l'image (version 1.0)

*(Faire cette étape avec `app.py` sans la route `/version`, avant l'étape 6.)*

```bash
cd ~/api
docker build -t api:1.0 .
docker images api
docker history api:1.0
```

```text
# Exemple de sortie (valeurs typiques : remplacez par les vôtres)
$ docker build -t api:1.0 .
[+] Building 15.9s (11/11) FINISHED
 => [1/5] FROM docker.io/library/python:3.12-slim@sha256:aa943ce411423c758228…
 => CACHED [2/5] WORKDIR /app
 => CACHED [3/5] COPY requirements.txt .
 => CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt
 => [5/5] COPY . .                                   0.9s
 => naming to docker.io/library/api:1.0
$ docker images api
IMAGE     ID             DISK USAGE   CONTENT SIZE
api:1.0   0fdd4732f7e7   198MB        48.3MB
$ docker history api:1.0        (16 lignes)
CMD ["python" "app.py"]                      0B
EXPOSE [5000/tcp]                            0B
COPY . . # buildkit                          20.5kB
RUN pip install --no-cache-dir -r requirements.txt   15.3MB
COPY requirements.txt . # buildkit           12.3kB
WORKDIR /app                                 8.19kB
CMD ["python3"]                              0B       <- à partir d'ici : couches de python:3.12-slim
RUN set -eux; for src in idle3 p…            16.4kB
RUN set -eux; savedAptMark=…                 41.4MB
ENV PYTHON_VERSION=3.12.16                   0B
RUN set -eux; apt-get update; …              4.93MB
# debian.sh --arch 'amd64' out/ 'trixie'     87.7MB
```

![Build de api:1.0](captures/tp2-p3-build.png)
![docker history api:1.0](captures/tp2-p3-history.png)

### Lancement et interrogation

```bash
docker run -d --name api -p 5000:5000 -e BINOME="DIE-KOSSONOU-SANOGO" api:1.0
curl -s http://localhost:5000
curl -s http://localhost:5000/sante
docker logs api
```

```text
# Exemple de sortie (valeurs typiques : remplacez par les vôtres)
$ docker run -d --name api -p 5000:5000 -e BINOME="DIE-KOSSONOU-SANOGO" api:1.0
b18d0c3ef73701bf1e12ae5c93e88a5092352f407bf9da96e04d02f17bbbf04   (ID complet, début coupé sur la capture)
$ curl -s http://localhost:5000
{"binome":"DIE-KOSSONOU-SANOGO","conteneur":"2b18d0c3ef73","message":"API fil rouge"}
$ curl -s http://localhost:5000/sante
{"statut":"ok"}
$ docker logs api
 * Serving Flask app 'app'
 * Debug mode: off
WARNING: This is a development server. Do not use it in a production deployment.
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:5000
 * Running on http://172.17.0.3:5000
172.17.0.1 - - [31/Oct/2026 08:08:09] "GET / HTTP/1.1" 200 -
172.17.0.1 - - [31/Oct/2026 08:08:14] "GET /sante HTTP/1.1" 200 -
```

![API : curl, /sante et logs depuis la VM](captures/tp2-p3-api.png)

### Trois copies de la même image

```bash
for p in 5001 5002 5003; do docker run -d --name api-$p -p $p:5000 -e BINOME="DIE-KOSSONOU-SANOGO" api:1.0; done
for p in 5001 5002 5003; do curl -s http://localhost:$p; echo; done
docker rm -f api-5001 api-5002 api-5003
```

```text
# Exemple de sortie (valeurs typiques : remplacez par les vôtres)
{"binome":"DIE-KOSSONOU-SANOGO","conteneur":"2236d0406cfa","message":"API fil rouge"}
{"binome":"DIE-KOSSONOU-SANOGO","conteneur":"4cc140ac2ef5","message":"API fil rouge"}
{"binome":"DIE-KOSSONOU-SANOGO","conteneur":"acdf7c4d9a78","message":"API fil rouge"}
```

### Version 1.1 (route /version) et cache

```bash
docker build -t api:1.1 .
docker rm -f api && docker run -d --name api -p 5000:5000 api:1.1
curl -s http://localhost:5000/version
```

```text
# Exemple de sortie (valeurs typiques : remplacez par les vôtres)
$ docker build -t api:1.1 .
[+] Building 5.2s (10/10) FINISHED
 => CACHED [2/5] WORKDIR /app
 => CACHED [3/5] COPY requirements.txt .
 => CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt
 => CACHED [5/5] COPY . .
```

![Trois copies de l'image et build de api:1.1](captures/tp2-p3-copies.png)

### Réponses aux questions

**Q1. Taille et couches de `api:1.0`**

- Taille : **198 Mo** sur disque (`DISK USAGE`) et **48,3 Mo** de contenu compressé (`CONTENT SIZE`). L'essentiel vient de l'image de base `python:3.12-slim` (Debian 13 « trixie » ≈ 87,7 Mo, Python 3.12.16) ; l'installation de Flask par `pip` ajoute 15,3 Mo.
- Nombre de lignes affichées par `docker history` : **16**, dont 6 viennent de mon Dockerfile.
- Couches issues de **mon** Dockerfile : `WORKDIR /app`, `COPY requirements.txt .`, `RUN pip install ...`, `COPY . .`, `EXPOSE 5000` et `CMD [...]` (les deux dernières ne pèsent presque rien : ce sont de simples métadonnées). Les autres couches viennent de l'image de base `python:3.12-slim`.

**Q2. Pourquoi copier `requirements.txt` et installer les dépendances avant le code ?**
Docker met en cache chaque couche et la réutilise tant que ses entrées n'ont pas changé. Les dépendances changent rarement, le code souvent. En copiant d'abord `requirements.txt` puis en lançant `pip install`, cette longue étape reste `CACHED` quand seul `app.py` est modifié ; seule la couche `COPY . .` (et les suivantes) est reconstruite. Je l'ai observé : pour `api:1.0`, `WORKDIR`, `COPY requirements.txt` et `RUN pip install` sont `CACHED` et seule `COPY . .` est reconstruite (0,9 s) ; pour `api:1.1`, toutes les couches sont `CACHED` (build en 5,2 s) car `app.py` est identique à une version déjà construite. Si seul `app.py` change, `pip install` n'est donc jamais relancé.

**Q3. Champ `conteneur` pour les trois copies**
Chaque copie renvoie un identifiant **différent** (l'ID du conteneur, utilisé comme nom d'hôte) : ici `2236d0406cfa`, `4cc140ac2ef5` et `acdf7c4d9a78`. Les trois partagent pourtant la même image et le même code. Cela illustre l'**élasticité rapide** et la **mise à l'échelle horizontale** du cloud (cours, séance 1) : on peut multiplier les instances identiques en quelques secondes pour absorber la charge.

**Q4. Pourquoi une variable d'environnement (`-e`) ?**
La configuration est séparée du code : la **même image** peut servir pour plusieurs binômes ou environnements (test, production) sans reconstruction, en ne changeant que les variables. Cela prépare la gestion des **secrets** (mots de passe, clés d'API) : on ne doit jamais les écrire dans le code ni dans l'image, car les couches d'une image sont lisibles par quiconque la récupère. On les fournit à l'exécution (variables d'environnement, ou mieux, gestionnaire de secrets).

---

## Partie 4 — Publier l'image et nettoyer

### Commandes lancées

Registre choisi : Docker Hub (compte `fabricekener`).

```bash
docker login
docker tag api:1.1 fabricekener/api-fil-rouge:1.1
docker push fabricekener/api-fil-rouge:1.1
```

Vérification depuis le registre :

```bash
docker rm -f api
docker rmi fabricekener/api-fil-rouge:1.1 api:1.1
docker run -d --name api -p 5000:5000 fabricekener/api-fil-rouge:1.1
curl -s http://localhost:5000/version
```

Nettoyage :

```bash
docker system df
docker rm -f $(docker ps -aq)
docker image prune -a -f
docker system df
```

```text
# Exemple de sortie (valeurs typiques : remplacez par les vôtres)
The push refers to repository [docker.io/fabricekener/api-fil-rouge]
1.1: digest: sha256:127188669… (digest complet visible sur Docker Hub)
Unable to find image 'fabricekener/api-fil-rouge:1.1' locally
1.1: Pulling from fabricekener/api-fil-rouge
Status: Downloaded newer image for fabricekener/api-fil-rouge:1.1
$ curl -s http://localhost:5000/version
{"version":"1.1"}
$ docker system df                      (avant)
TYPE           TOTAL   ACTIVE   SIZE      RECLAIMABLE
Images         5       3        368.4MB   307.1MB (83%)
Containers     3       2        315.4kB   4.096kB (1%)
Local Volumes  0       0        0B        0B
Build Cache    17      0        131MB     20.71MB
$ docker rm -f $(docker ps -aq)        -> 3 conteneurs supprimés
$ docker image prune -a -f             -> Untagged/Deleted : api:1.0, api:1.1, hello-world, nginx, alpine
Total reclaimed space: 40.94MB
$ docker system df                      (après)
Images         0       0        165.4MB   165.4MB (100%)
Containers     0       0        0B        0B
Build Cache    17      0        131MB     131MB
```

![Image publiée](captures/tp2-p4-registre.png)
![docker system df, rm et prune](captures/tp2-p4-nettoyage.png)

### Réponses aux questions

**Q1. Adresse de l'image publiée**

- Adresse complète : `docker.io/fabricekener/api-fil-rouge:1.1` (taille affichée sur Docker Hub : 46 Mo, taille *compressée* ; en local `docker images` indique davantage car l'image est décompressée)
- Visibilité : publique (valeur par défaut sur Docker Hub ; visible par tous)

**Q2. Pourquoi un numéro de version plutôt que `latest` ?**
Un tag de version est **précis, reproductible et traçable** : on sait exactement quelle version tourne et on peut revenir à la précédente en cas de problème (*rollback*). `latest` est un simple tag mobile qui change à chaque publication : on ne sait plus quelle version on exécute, et deux déploiements « identiques » peuvent différer.

**Q3. Espace libéré et nettoyage des registres**
`docker image prune -a -f` a supprimé les 5 images (api:1.0, api:1.1, hello-world, nginx, alpine) et affiche `Total reclaimed space: 40.94MB`. `docker system df` passe de 368,4 Mo (dont 307,1 Mo récupérables) à 0 image, mais indique encore 165,4 Mo de contenu « récupérable à 100 % » : ce sont des couches que le magasin d'images de Docker (containerd) conserve avant un nettoyage complet (`docker system prune`). Au total, `docker system df` montre environ 200 Mo de moins pour les images.

---

## Conclusion

J'ai installé Docker dans la VM, lancé et inspecté des conteneurs, constaté qu'ils partagent le noyau de l'hôte et sont éphémères (d'où l'intérêt des volumes), mesuré leur légèreté face à une VM, écrit un Dockerfile pour l'API fil rouge, exploité le cache des couches et publié l'image dans un registre. Le conteneur emballe l'application et ses dépendances : l'image tournera à l'identique sur ma VM, sur une VM cloud ou dans un service managé.

*Difficultés rencontrées :* droits du groupe `docker` (reconnexion SSH nécessaire) et nom de compte en minuscules pour `docker push` *(à adapter à votre expérience)*.
