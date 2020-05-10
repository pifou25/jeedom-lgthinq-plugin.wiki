# Welcome to the jeedom-lgthinq-plugin wiki!

Plugin LG Smart Thinq pour Jeedom!

# Installation

Pour l'instant le plugin est en mode "dev". il faut switcher sur la branche dev, télécharger le code et copier le sous-répertoire lgthinq dans le répertoire "plugin" de jeedom. Et pis c'est tout :) 

lien vers le dev : https://github.com/pifou25/jeedom-lgthinq-plugin/tree/dev

# Configuration en 3 étapes

## Choisir le pays et la langue

Puis cliquer sur le bouton vert "Gateway" ceci doit ouvrir une popup sur le portail LG Account correspondant au choix.

## S'identifier sur le site LG

_Si le Gateway ne vous a pas redirigé vers le portail LG account ( popup bloquée probablement?) cliquez sur le bouton "LG Account Login"_ :) 

Une fois authentifié sur le portail LG, ceci doit vous rediriger vers une page toute blanche, ce n'est pas une erreur! récupérer l'URL de cette page, et la copier / coller dans la configuration jeedom / step 2

_Cette URL est de la forme: `https://fr.m.lgaccount.com/login/iabClose?access_token=<token1>&refresh_token=<token2>&oauth2_backend_url=https://gb.lgeapi.com/`_

## Refresh Token

Ceci afin de pousser le paramètre (l'URL de redirection contient le token LG) et finaliser la configuration. Le bouton "Sauvegarder" a le même effet.

Voilà, vous pouvez tester avec le ping server que tout a bien fonctionné.
Vous pouvez aussi modifier le port utilisé par le serveur (5025 par défaut).
