# QR PASS — contrôle d'accès par QR

Application web autonome (un seul fichier HTML) pour émettre des badges QR, contrôler un passage et enregistrer les entrées et sorties.

**En ligne :** https://issatenor2023-ui.github.io/qr-pass/
**Fichier unique :** index.html (téléchargeable depuis ce dépôt)

## Fonctions

- **Badges** : nom, fonction, service, matricule, photo, date de validité ; QR signé (empreinte SHA-256 avec clé locale) ; affichage, impression par planches de deux, export CSV.
- **Contrôle** : lecture par caméra (jsQR) ou saisie manuelle ; vérification de la signature, de la présence en base, de l'activation et de la validité ; refus motivé (inconnu, désactivé, expiré, falsifié, déjà scanné).
- **Journal** : entrée/sortie alternée automatiquement, anti-passback réglable, filtre par date et par nom, export CSV, effacement protégé.
- **Administration** : mot de passe défini au premier lancement (SHA-256 + sel), verrouillage automatique après 10 minutes, changement de mot de passe.
- **Langues** : français, anglais, russe.
- **Données** : IndexedDB sur l'appareil ; sauvegarde et restauration JSON pour transférer d'un téléphone à l'autre.

## Mise en service

1. Ouvrir le lien dans Chrome. Accès par défaut : identifiant **admin**, mot de passe **Nimba2027**, modifiables dans Réglages, carte « Compte administrateur ».
2. Définir le mot de passe administrateur.
3. Onglet Personnel : créer les badges.
4. Onglet Badges : sélectionner et imprimer.
5. Onglet Scanner : autoriser la caméra, présenter le badge.

La caméra exige HTTPS (c'est le cas sur GitHub Pages) ou localhost.

## Installation sur le téléphone

Chrome, menu ⋮ → « Ajouter à l'écran d'accueil ». L'application s'ouvre alors en plein écran comme une application.

Pour un APK : App Inventor (ai2.appinventor.mit.edu), projet neuf, composant WebViewer en pleine page avec l'adresse ci-dessus, puis Build → Android App (.apk).

## Limites connues

- Les données restent propres à chaque appareil : deux téléphones ne partagent pas la même base. Pour un contrôle centralisé multi-postes, il faut un serveur (Supabase, Google Sheets ou API dédiée) ; je peux préparer le connecteur sur demande.
- Le QR est signé localement : il n'est pas falsifiable sans la clé de l'appareil, mais une base copiée ailleurs peut être lue par son détenteur.
- Un badge perdu peut être désactivé (il est alors refusé même si le QR est valide).

## Technique

- Un seul fichier : HTML + CSS + JS, bibliothèques jsQR et qrcode-generator intégrées.
- Aucun appel réseau, aucune donnée envoyée.

Edit by Idrissdev@2027
