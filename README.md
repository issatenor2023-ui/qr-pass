# Nimba Pass — contrôle d'accès par QR

Application web autonome (un seul fichier HTML) pour émettre des badges QR, contrôler les passages et tenir le journal des entrées et sorties.

- Page : https://issatenor2023-ui.github.io/qr-pass/
- Fichier unique : index.html
- Langues : français, anglais, russe

## Fonctions
- Badges : nom, fonction, service, matricule, photo, validité ; QR signé.
- Contrôle : caméra automatique, ou saisie manuelle du code ; refus motivé (inconnu, désactivé, expiré, falsifié, doublon).
- Alternance stricte : une entrée appelle une sortie, jamais deux entrées de suite.
- Journal : filtres, export CSV, effacement protégé.
- Impression : badge 54 × 86 mm, trois par rangée sur A4.

## Accès
L'accès administrateur est protégé par identifiant et mot de passe, définis à la première ouverture puis modifiables dans Réglages. Les identifiants ne sont pas publiés dans ce dépôt.

## Sécurité
- Signature SHA-256 des QR.
- Mot de passe conservé en PBKDF2-SHA256 (150 000 itérations), jamais en clair.
- Blocage 60 s après 5 tentatives ; verrouillage après 10 min d'inactivité.
- Journal d'administration des connexions et des opérations.

## Données
Stockage local IndexedDB, par appareil et par navigateur. Sauvegarde et restauration JSON dans Réglages.

Signature : Edit by Idrissdev@2027
