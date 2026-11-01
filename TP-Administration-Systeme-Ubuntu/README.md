# TP Administration Système Ubuntu — Introduction au Cloud Computing

Comptes rendus des travaux pratiques de virtualisation, de réseau et de conteneurs.

**Participants :** DIE HAISSEMON FABRICE, KOSSONOU JEAN ARISTIDE, SANOGO SEGUE BAKARY

## Contenu

| Dossier | Séance | Sujet |
| --- | --- | --- |
| [`TP1-Installation-VirtualBox/`](TP1-Installation-VirtualBox/README.md) | 1 | Installation de VirtualBox, création d'une VM Ubuntu Server, accès SSH, instantanés et clones |
| [`TP2-VM-en-reseau/`](TP2-VM-en-reseau/README.md) | 2 | Deux VM en réseau (réseau NAT `tp-cloud`), serveur Nginx, pare-feu `ufw`, mesures |
| [`TP3-Docker/`](TP3-Docker/README.md) | 3 | Premiers conteneurs Docker, comparaison VM / conteneur, image `api-fil-rouge` publiée sur Docker Hub |

Chaque dossier contient le compte rendu (`README.md`, affiché directement par GitHub) et un sous-dossier `captures/` avec les captures d'écran utilisées.
Le dossier [`TP3-Docker/api/`](TP3-Docker/api/) contient le code de l'API (`app.py`, `requirements.txt`, `Dockerfile`, `.dockerignore`).

## Image Docker publiée

```bash
docker pull fabricekener/api-fil-rouge:1.1
```

## Arborescence

```text
TP-Administration-Systeme-Ubuntu/
├── README.md
├── TP1-Installation-VirtualBox/
│   ├── README.md
│   └── captures/
├── TP2-VM-en-reseau/
│   ├── README.md
│   └── captures/
└── TP3-Docker/
    ├── README.md
    ├── captures/
    └── api/
```
