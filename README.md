# QR PASS — contrôle d'accès par QR

Application de badgeage pour la Police nationale guinéenne : émission de badges QR signés, vérification à l'entrée des locaux, journal des passages.

## Accès
- Page : https://issatenor2023-ui.github.io/qr-pass/
- Fichier unique : https://raw.githubusercontent.com/issatenor2023-ui/qr-pass/main/index.html
- Compte par défaut : **admin / Nimba2027**, modifiable dans Réglages → Compte administrateur.

## Règles de passage
- Un badge produit une **entrée**, puis obligatoirement une **sortie**, puis une entrée, etc.
- Deux entrées consécutives avec le même badge sont impossibles, quelle que soit la durée.
- Un délai anti-doublon (3 s par défaut, réglable) empêche la caméra d'enregistrer deux fois la même lecture.

## Sécurité
- Signature SHA-256 du contenu du QR : un badge bricolé est refusé.
- Mot de passe administrateur conservé en PBKDF2-SHA256 (150 000 itérations), jamais en clair.
- Blocage 60 s après 5 tentatives ratées ; verrouillage automatique après 10 min d'inactivité.
- Journal d'administration : connexions, échecs, créations et suppressions de badges, effacement du journal.

## Données
Stockage local IndexedDB, par appareil et par navigateur. Sauvegarde/restauration JSON dans Réglages.

Signature : Edit by Idrissdev@2027
