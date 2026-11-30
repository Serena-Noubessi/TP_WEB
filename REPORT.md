# REPORT — MOST VIBE : partage de fichiers audio entre utilisateurs

Ce rapport décrit le travail fait pour la partie « partage entre utilisateurs » du TP :
- les fonctionnalités demandées et ce qui a été réalisé ;
- les interfaces retenues ;
- les choix techniques ;
- le découpage du travail en étapes ;
- les tests et leurs résultats.

**Le projet en bref**
- **Nom :** MOST VIBE.
- **Point de départ :** le projet « Guitar Practice Cloud » du TP, devenu un mini réseau social de partage de musique. On peut y envoyer ses morceaux, les rendre publics ou privés, les partager avec des amis, les écouter, les commenter et les mixer.
- **Frontend :** Angular 22. Composants autonomes, signaux, routes chargées à la demande.
- **Backend :** Node.js avec Express 5 et Mongoose 9.
- **Base de données :** MongoDB Atlas.

**Documents détaillés, pour aller plus loin :**

| Document | Contenu |
|---|---|
| [`API_CONTRACT.md`](API_CONTRACT.md) | Chaque route de l'API : méthode, URL, authentification, corps, réponses, erreurs |
| [`RAPPORT_IA.md`](RAPPORT_IA.md) | Historique daté des demandes faites à l'assistant IA |
| [`LIVRABLES_MOST_VIBE.md`](LIVRABLES_MOST_VIBE.md) | Résumé des changements, services à configurer, mise en ligne |
| [`TESTS_MOST_VIBE.md`](TESTS_MOST_VIBE.md) | Lien entre chaque point demandé et les tests qui le vérifient |
| [`tests-navigateur/RESULTATS.md`](tests-navigateur/RESULTATS.md) | Résultats détaillés de la recette dans le navigateur |

---

## 1. Fonctionnalités demandées et ce qui a été réalisé

| Demandé par le sujet | Réalisé dans MOST VIBE |
|---|---|
| Un fichier **public** peut être recherché et trouvé par tout le monde | Chaque piste a une visibilité. Une piste **Publique** apparaît dans Explorer et dans la recherche, même pour un visiteur sans compte |
| Afficher les **fichiers récemment ajoutés** | La page d'accueil a une section « Ajouts récents » (les dernières pistes publiques). Explorer trie par défaut du plus récent au plus ancien |
| Un fichier peut être **privé** | **Privé** est la visibilité par défaut. Une piste privée n'est visible que par son propriétaire, et le serveur la refuse à tous les autres, même par un lien direct vers le fichier |
| Le **partager avec des amis** | Troisième visibilité, **Amis choisis** : le propriétaire choisit, parmi ses amis, qui peut écouter la piste. Une piste peut aussi être envoyée dans une conversation |
| Réseau social : **inviter, ajouter, supprimer des amis** | Recherche de profils par nom (jamais par e-mail). Invitation, acceptation, refus, annulation, retrait d'un ami et blocage |
| **Voir l'activité des amis** | « Fil d'activité » : les nouvelles pistes et les mixages de mes amis, limités à ce que j'ai le droit d'écouter. S'y ajoutent les notifications (cloche) et les compteurs |
| **Stopper un partage** | Dans « Visibilité et partage », on voit la liste des personnes qui ont accès. « Retirer l'accès » coupe l'accès tout de suite : le serveur refuse la piste dès la requête suivante. Repasser une piste en Privé retire tous les accès choisis. Retirer un ami ou le bloquer retire aussi ses accès |
| **Rechercher des fichiers** (« search files ») | Page Explorer : recherche par texte libre (titre, auteur, album, tag), filtres par style, auteur, album et tag, tri « plus récents » ou par titre. Une recherche dans ses propres fichiers existe aussi dans « Ma bibliothèque » |

En plus de ce que demande le sujet, ces fonctions ont été ajoutées :
- « J'aime », favoris et playlists ;
- messagerie entre amis, avec des « cartes musicales » ;
- mixages et remixes, avec l'accord de l'auteur et des crédits qu'on ne peut pas modifier ;
- paramètres de confidentialité, signalements et administration ;
- forme d'onde de chaque morceau ;
- bouton « Télécharger » ;
- commentaires ;
- abonnement à un artiste ;
- partage de playlists.

---

## 2. Interfaces utilisateur retenues

Avant d'écrire le code, chaque écran a été discuté avec l'assistant IA. Pour chaque besoin, le tableau donne le choix retenu et sa raison.

| Besoin | Interface retenue | Pourquoi |
|---|---|---|
| Se déplacer dans le site | Menu vertical à gauche sur ordinateur, barre d'onglets en bas sur téléphone. Un lecteur audio reste en bas de l'écran sur toutes les pages | La musique continue quand on change de page, et le site reste utilisable sur mobile |
| Trouver des fichiers publics | Page **Explorer** : champ de recherche et filtres par style, avec des cartes (pochette, titre, style, auteur, bouton lecture). Page **Accueil** : sections « Ajouts récents », « Sélection », « Mixages » | Les cartes se lisent d'un coup d'œil. L'accueil et Explorer fonctionnent sans compte |
| Choisir qui peut écouter | Une fenêtre « **Visibilité et partage** » : 3 choix expliqués en une phrase (Privé, Amis choisis, Public), puis la recherche d'un ami et la liste des accès avec « Retirer l'accès » | Tout le partage se fait au même endroit. On voit toujours qui a accès |
| Stopper un partage | Bouton « Retirer l'accès », avec confirmation. Le message précise qu'**un fichier déjà téléchargé ne peut pas être récupéré à distance** | L'utilisateur sait exactement ce que fait le retrait |
| Gérer ses amis | Page **Amis** à onglets : Fil d'activité, Mes amis, Abonnements, Invitations, Trouver des amis, Bloqués. Des pastilles comptent les invitations reçues | Chaque action sociale a son onglet. Les nouveautés se voient tout de suite |
| Retrouver ses fichiers | Page **Ma bibliothèque** à onglets : fichiers, albums, playlists, favoris, « Partagés avec moi », projets de mixage | « Partagés avec moi » regroupe ce que les amis ont partagé |
| Voir une piste en détail | Page d'une piste (`/t/…`) : grande forme d'onde, écoute, téléchargement et commentaires | Elle peut être partagée par un simple lien |
| Visiteur qui veut aimer une piste | Il est invité à se connecter. Après la connexion, l'action est faite **automatiquement** et il revient sur sa page | Il ne perd pas ce qu'il était en train de faire |

Chaque liste a un **état vide** qui dit quoi faire (« Vous n'avez pas encore d'amis… Trouver des amis »). Si le serveur ne répond pas, le site affiche un message clair plutôt qu'un « Chargement… » sans fin.

---

## 3. Choix techniques

### Règle d'accès unique, vérifiée par le serveur

Une seule fonction côté serveur, `canRead`, décide si quelqu'un peut lire une piste. La réponse est oui dans trois cas :
- il est le propriétaire ;
- la piste est publique ;
- il a un accès actif (collection `TrackAccess`), donné par « Amis choisis » ou par l'envoi dans un message.

Cette règle est appliquée **à chaque requête** : liste, recherche, écoute du fichier audio, pochette, téléchargement, commentaires, playlists. Le site ne fait qu'afficher : la sécurité ne repose pas sur l'interface.

Codes de réponse quand l'accès est refusé :
- `401` pour un visiteur ;
- `403` pour un utilisateur connecté sans droit ;
- `404` quand le serveur ne doit pas révéler qu'une ressource existe (playlist privée, compte bloqué).

### Modèle de données (MongoDB, Mongoose)

| Collection | Rôle |
|---|---|
| `tracks` | Piste : propriétaire, titre, style, **visibilité** (`private`, `friends` ou `public`), tags, album, durée, forme d'onde |
| `trackaccesses` | Accès donnés à une personne : actif ou retiré, avec la date. Le retrait est gardé comme trace |
| `friendships` | Invitations et amitiés. Une clé de paire unique (`pairKey`) empêche les doublons |
| `blocks` | Blocages |
| `notifications` | Notifications (invitation, partage, message, commentaire, abonnement…) |
| `conversations`, `messages` | Messagerie |
| `reactions`, `playlists` | J'aime, favoris et playlists |
| `comments`, `follows` | Commentaires et abonnements |

Les recherches publiques utilisent une **agrégation MongoDB paginée** (`mongoose-aggregate-paginate-v2`). Elle ne garde que les pistes publiques et ajoute le nom de l'auteur, jamais son e-mail.

### Migrations et sauvegardes

- **Migrations :** la base évolue par **5 migrations réversibles** (001 à 005).
- **Retour en arrière sans perte :** une collection non vide est renommée (`rollbackNNN_…`) au lieu d'être effacée.
- **Sauvegardes :** la vraie base a été sauvegardée avant chaque migration (`npm run backup`).

### Frontend

- Composants Angular autonomes, état géré avec les **signaux** (`signal`, `computed`).
- Un service par domaine : `TrackService`, `LibraryService`, `SocialService`, `CommentsService`, etc.
- Un **intercepteur HTTP** ajoute le jeton de connexion. Si la session expire (`401`), il déconnecte l'utilisateur et le renvoie à la connexion avec la page à retrouver.

### Sécurité

- Mots de passe hachés (bcrypt).
- Jeton JWT valable 2 h.
- En production, le serveur refuse de démarrer sans un secret JWT d'au moins 32 caractères.
- Liste des sites autorisés (CORS) réglable.
- Un compte suspendu ou supprimé perd sa session tout de suite.

---

## 4. Découpage du travail

Le travail a été découpé en étapes. Chaque étape a été codée, testée, puis validée par l'étudiante avant de passer à la suivante.

| Étape | Contenu | Date |
|---|---|---|
| 0 | Préparation : branche de travail, sauvegarde de la base, système de migrations | 14/10/2026 |
| 1 | Identité visuelle, navigation, pages publiques (accueil, Explorer), **recherche**, **ajouts récents**, règle d'accès sur tous les fichiers | 14/10/2026 |
| 2 | Bibliothèque, j'aime et favoris, playlists, **Privé / Amis choisis / Public**, **retrait d'un partage** | 14/10/2026 |
| 3 | **Amis** (inviter, accepter, refuser, retirer, bloquer), profils, **fil d'activité des amis**, notifications, messagerie | 14/10/2026 |
| 4 | Mixages et remixes, paramètres, signalements, administration | 14/10/2026 |
| 5 | Finitions (états vides, erreurs, session expirée), recette complète, documentation | 15-16/10/2026 |
| 6 | Forme d'onde, téléchargement, commentaires, abonnements, partage de playlists | 02/11/2026 |

---

## 5. Tests et résultats

Chaque nouvelle fonctionnalité a ses tests. Il y a trois niveaux.

| Niveau | Commande | Résultat |
|---|---|---|
| **Serveur** : tests d'intégration contre la vraie API et MongoDB, dans des bases de test séparées et effacées | `cd backend && npm test` | **42 réussis, 0 échoué** (19/11/2026) |
| **Site** : tests unitaires Angular (Vitest) | `cd frontend-starter && npm test` | **61 réussis, 0 échoué** (19/11/2026) |
| **Recette navigateur** : Chrome sans fenêtre et muet, 3 comptes de démonstration (Alice, Bob, Chloé) | `node tests-navigateur/run-all.mjs` | **234 réussis, 0 échoué** (dernière exécution le 02/11/2026) |

### Tests du serveur (42)

| Fichier | Ce qui est vérifié | Tests |
|---|---|---|
| `api.test.js` | Santé de l'API, schémas, pagination, envoi et lecture authentifiée d'un fichier, CORS, service du site compilé, fichiers MPEG | 7 |
| `most-vibe-public.test.js` | **La recherche publique ne renvoie jamais de piste privée**. Recherche par titre, auteur, style, album et tag. Accueil (sections publiques seulement). Lien direct refusé sans droit. Seul le propriétaire modifie sa piste | 5 |
| `most-vibe-library.test.js` | Migration réversible. J'aime et favoris. Recherche de profils par nom seulement. **Amis choisis : A donne accès à B, C reste refusé, puis retrait de l'accès**. **Repasser en Privé retire les accès**. Playlists filtrées selon le lecteur. Albums. Nettoyage quand une piste est supprimée | 9 |
| `most-vibe-social.test.js` | **Invitations : envoyer, accepter, refuser, annuler, retirer un ami**. Profil et relation. « Amis choisis » réservé aux amis. **Fil d'activité**. Messagerie et « Partage interrompu ». Blocage | 6 |
| `most-vibe-step4.test.js` | Brouillons de mixage. Remix avec autorisation. Crédits qu'on ne peut pas modifier. Paramètres. Signalements. Administration. Suppression du compte | 8 |
| `most-vibe-step6.test.js` | Migration 005. Forme d'onde. **Téléchargement avec les mêmes droits que l'écoute**. **Commentaires selon les droits**. Abonnements. **Playlist partagée puis retirée** | 7 |

### Tests unitaires du site (61)

| Fichier | Ce qui est vérifié | Tests |
|---|---|---|
| `track.service.spec.ts` | Pagination et filtre de la liste, progression de l'envoi, erreur d'envoi | 3 |
| `tracks-page.spec.ts` | Progression, double envoi bloqué, messages de succès et d'échec | 2 |
| `public.service.spec.ts` | La recherche publique n'envoie que les filtres remplis. Chargement de l'accueil | 2 |
| `library.spec.ts` | Action d'un visiteur faite après la connexion, retour sur une page interne seulement, j'aime affiché tout de suite puis annulé si le serveur refuse | 6 |
| `social.spec.ts` | Compteurs (invitations, messages, notifications), envoi d'une piste dans une conversation, texte de chaque notification | 4 |
| `step4.spec.ts` | Publication d'un mixage, crédits, suppression du compte | 4 |
| `step6.spec.ts` | Calcul et affichage de la forme d'onde, nom du fichier téléchargé, commentaires, abonnements, **partage et retrait d'une playlist**, nouvelles notifications | 7 |
| `auth.interceptor.spec.ts` | Session expirée ou compte suspendu : déconnexion et retour à la connexion | 4 |
| `audio-player.service.spec.ts` | Lecteur : vitesse, volume, répétition, enchaînement des morceaux | 7 |
| `category.model.spec.ts`, `audio-formats.spec.ts`, `remote-audio.spec.ts`, `jamendo-catalog.spec.ts` | Styles musicaux, formats audio acceptés, morceaux en ligne | 22 |

### Recette dans le navigateur (234 vérifications)

La recette rejoue les vrais parcours dans Chrome, avec trois comptes de démonstration : Alice, Bob, Chloé.

| Étape | Exemples de vérifications | Résultat |
|---|---|---|
| 1. Pages publiques | Un visiteur trouve une piste publique ; une piste privée n'apparaît jamais ; le lien direct est refusé | 30/30 |
| 2. Bibliothèque et partage | Alice donne l'accès à Bob : Bob peut écouter, Chloé reçoit un refus `403`. Alice retire l'accès : Bob est refusé immédiatement | 38/38 |
| 3. Amis et messages | Invitation, acceptation, fil d'activité, blocage | 51/51 |
| 4. Mixages et administration | Remix avec autorisation, paramètres, administration | 49/49 |
| 5. Finitions | États vides, serveur en panne, session expirée | 29/29 |
| 6. Ajouts | Forme d'onde, téléchargement selon les droits, commentaires, abonnements, playlist partagée puis retirée | 37/37 |

### Défauts trouvés grâce aux tests

Les tests ont révélé de vrais défauts, tous corrigés puis retestés. Exemples :
- une migration rejouée sur la base de démonstration écrasait le style des pistes ;
- un « j'aime » pouvait disparaître de l'écran juste après la connexion ;
- certaines pages restaient blanches à cause d'une balise `<base href>` manquante ;
- la page des paramètres restait sur « Chargement… » quand le serveur ne répondait pas.

La liste complète est dans [`LIVRABLES_MOST_VIBE.md`](LIVRABLES_MOST_VIBE.md), section 2.

---

## 6. Limites connues

- Le site **n'est pas mis en ligne** : tout a été vérifié en local, avec la base MongoDB Atlas. Les étapes de mise en ligne sont prêtes dans `LIVRABLES_MOST_VIBE.md`.
- Un fichier déjà téléchargé par un ami ne peut pas être « repris » quand on retire son accès. Le site le dit clairement à l'utilisateur.
- Les fichiers audio sont stockés sur le disque du serveur. Pour une vraie mise en ligne, un stockage objet (comme S3) serait préférable.
