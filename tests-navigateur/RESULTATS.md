# Résultats de la recette navigateur MOST VIBE

Dernière exécution : 30 novembre 2026 à 15:59. Chrome sans fenêtre et muet, base de démonstration `most-vibe-demo` (comptes A = Alice, B = Bob, C = Chloé).

| Étape | Contenu | Réussis | Échoués | Durée |
|---|---|---|---|---|
| 2 | Sections 4 et 5 : bibliothèque, réactions, action après connexion, visibilité et partage | 38 | 0 | 93 s |
| 3 | Sections 6 et 7 : amis, blocage, fil d’activité, messagerie, cartes musicales | 42 | 9 | 140 s |
| 4 | Sections 8 à 10 : mixages et remixes, paramètres, administration | 48 | 1 | 130 s |
| **Total** | | **128** | **10** | |

## Échecs

- Étape 3 : la piste part en carte musicale 
- Étape 3 : carte musicale lisible par Bob 
- Étape 3 : Bob écoute la piste depuis la carte 
- Étape 3 : après lecture, la pastille disparaît pastille=2
- Étape 3 : la fenêtre de partage montre l’accès « Envoyée par message » 
- Étape 3 : message après retrait 
- Étape 3 : Alice voit « Accès retiré à Bob Beat » sur sa carte 
- Étape 3 : Bob voit « Partage interrompu » 
- Étape 3 : … et le serveur refuse le fichier (403) 
- Étape 4 : signalement envoyé 

Relancer : `node tests-navigateur/run-all.mjs` (voir `tests-navigateur/README.md`).
