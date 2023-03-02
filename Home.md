# Welcome to the jeedom-lgthinq-plugin wiki!

Plugin LG Smart Thinq pour Jeedom!

_**tip:**_ La Doc Officielle de ce plugin est dispo ici : https://pifou25.github.io/jeedom-lgthinq-plugin/fr_FR/ il s'agit du rep /docs de la branche de dev.

# Installation

Vous pouvez l'installer via [l'install jeedom / github](https://github.com/NextDom/NextDom/wiki/Comment-faut-il-configurer-la-source-github-pour-Jeedom-%3F) avec ces infos:

ID logique du plugin = **lgthinq**

utilisateur = **pifou25**

nom du dépot = **jeedom-lgthinq-plugin**

branche = **master**

Une fois la copie des fichiers réussie, vous pouvez **activer** le plugin. Puis faire une **installation des dépendances**, c'est indispensable la première fois! Cette installation est très longue sur une box smart ou sur un jeedom tournant sur un linux debian jessie, laissez donc tourner l'installation des dépendances jusqu'à 1H si besoin ! (beaucoup plus rapide sur buster)

# Configuration en 3 étapes

## Choisir le pays et la langue

Le Pays est sur 2 lettres majuscule (FR) et la langue est une combinaison langue + pays (fr_FR ou fr_CA ...)

Puis cliquer sur le bouton vert "Gateway" : ceci doit ouvrir une popup sur le portail LG Account correspondant au choix.

## S'identifier sur le site LG

_Si le Gateway ne vous a pas redirigé vers le portail LG account ( popup bloquée par votre navigateur?) cliquez sur le bouton "LG Account Login"_ :) 

Une fois authentifié sur le portail LG, ceci doit vous rediriger vers une page toute blanche, ce n'est pas une erreur! récupérer l'URL de cette page, et la copier / coller dans la configuration jeedom / step 2

_Cette URL est de la forme:_ `https://fr.m.lgaccount.com/login/iabClose?access_token=<token1>&refresh_token=<token2>&oauth2_backend_url=https://gb.lgeapi.com/`

## Refresh Token

Ceci afin de pousser le paramètre (l'URL de redirection contient le token LG) et finaliser la configuration. Le bouton "Sauvegarder" a le même effet.

Voilà, vous pouvez tester avec le ping server que tout a bien fonctionné, le bouton "ping" vous donne les infos suivantes:

LgThinq plugin **server ok**, running since **Sun Jun 14 2020 16:16:27** GMT+0200 (heure d’été d’Europe centrale), token config is **true**

Vous pouvez aussi modifier le port utilisé par le serveur (5025 par défaut). _Et l'URL pour les utilisateurs avertis (si vous lancez manuellement le serveur ailleurs...)_

# Synchronisation

Vous pouvez utiliser ce bouton pour **découvrir** les appareils LG connectés sur votre compte LG et les importer dans Jeedom.

Dans la popup, cocher les appareils à importer, et leur affecter le bon modèle de configuration dans la liste.

**enregistrer** puis faire **F5 pour mettre à jour la page** avec les nouveaux objets générés.

# Git Tips !

Branches renommées, dev est devenu master, mettre à jour le .git local en cli:
```
git branch -m dev master
git fetch origin
git branch -u origin/master master
git remote set-head origin -a
```