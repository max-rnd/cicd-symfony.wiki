# Intégration continue avec Symfony / Docker / AWS EC2

## 1. Projet Symfony et config Docker

Récupérer les fichiers : [https://github.com/zet74/symfonydocker](https://github.com/zet74/symfonydocker)

Vérifier la config Docker:
* Dans `docker-compose.yml`, vérifier les ports de sortie NGINX

_**Attention**: PHP 8 est incompatible avec certaine fonctionnalité de symfony, utiliser l'image `php:7-fpm-alpine`à la place résous ces problèmes_

## 2. AWS

### Création de la VM

* Dans la console AWS, se rendre dans la partie EC2, `Lancer une instance`
* Choisir `Ubuntu Server 20.04…`
* Choisir un type d'instance (au minimum `micro`) et cliquer sur `Vérifier et lancer`

### Ouverture des ports

* Dans la le menu ``Instances`, dans la partie `Sécurité`, cliquer sur le groupes de sécurité
* Dans `Règles entrantes`, cliquer sur `Modifier les règles entrantes`
* Ajouter les règles "HTTP" et "HTTPS" avec comme source `0.0.0.0/0` et enregistrer

### Installation de Docker

* Se connecter à la VM en SSH (bouton `Se connecter` pour + d'info)
* Suivre les étapes d'installation de la doc officielle: [https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/)
* Installer également docker-compose: [https://docs.docker.com/compose/install/](https://docs.docker.com/compose/install/)

### Test de mise en prod (manuel)

* Cloner votre projet et lancer docker: 

`git clone <url_repo>`

`cd <nom_du_repo>/docker`

`docker-compose up -d`
