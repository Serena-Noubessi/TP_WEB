<div align="center">

# MOST VIBE

**Le réseau social du partage musical** : publiez vos morceaux, choisissez qui peut les écouter, partagez-les avec vos amis, mixez-les et remixez ceux des autres.

![Angular](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-22+-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)
![Tests](https://img.shields.io/badge/tests-42%20serveur%20%C2%B7%2061%20site%20%C2%B7%20234%20navigateur-brightgreen)

Projet de TP — M1 MIAGE 2026-2027 · Développement web full stack (Angular + Node.js)

</div>

![Page d'accueil de MOST VIBE](docs/captures/accueil.png)

---

## Travail en groupe

Ce projet a été réalisé **en groupe**. Chaque membre a développé **sa propre version** de l'application sur son ordinateur, à partir du même sujet et avec **les mêmes fonctionnalités**. L'interface et certains choix de réalisation diffèrent d'une version à l'autre.

| Membre | Dépôt |
|---|---|
| Ingride NOUBESSI TAKOUGA | [Serena-Noubessi/TP_WEB](https://github.com/Serena-Noubessi/TP_WEB) (ce dépôt) |
| Guy Wilfried TCHOUTA | [most-wilfried](https://github.com/most-wilfried) |

---

## Démonstration vidéo

▶️ **[Voir la démonstration de MOST VIBE](https://drive.google.com/file/d/1vVJfwiHd9giGYAmpmZq-ygYH2_7rcXy3/view?usp=sharing)** (22 min, Google Drive)

---

## Sommaire

- [Travail en groupe](#travail-en-groupe)
- [Démonstration vidéo](#démonstration-vidéo)
- [Le projet](#le-projet)
- [Fonctionnalités](#fonctionnalités)
- [Captures d'écran](#captures-découran)
- [Architecture et technologies](#architecture-et-technologies)
- [Installation et lancement](#installation-et-lancement)
- [Démonstration avec des comptes prêts à l'emploi](#démonstration-avec-des-comptes-prêts-à-lemploi)
- [Tests](#tests)
- [Documentation](#documentation)

---

## Le projet

MOST VIBE part de l'application de TP « Guitar Practice Cloud » (envoi et lecture de pistes audio), transformée en **mini réseau social de partage audio**. Le sujet demandait :

| Exigence du sujet | Dans MOST VIBE |
|---|---|
| Un fichier **public** peut être recherché et trouvé par tout le monde | Page **Explorer** et recherche, accessibles même sans compte |
| Afficher les **fichiers récemment ajoutés** | Section « Ajouts récents » de l'accueil ; tri « plus récents » dans Explorer |
| Un fichier peut être **privé** | « Privé » par défaut ; le serveur refuse le fichier aux autres, même par lien direct |
| Le **partager avec des amis** | Visibilité « **Amis choisis** » : le propriétaire choisit qui peut écouter |
| **Inviter, ajouter, supprimer des amis**, voir leur **activité** | Page Amis : invitations, retrait, blocage, fil d'activité, notifications |
| **Stopper un partage** | « Retirer l'accès » : effet immédiat, vérifié par le serveur à chaque requête |
| **Rechercher des fichiers** | Recherche par titre, auteur, album, tag, avec filtres par style |
| Tests unitaires et rapport | 3 niveaux de tests (voir [Tests](#tests)) et rapport [`REPORT.md`](REPORT.md) |

---

## Fonctionnalités

### Écouter et découvrir
- **Accueil et Explorer sans compte** : ajouts récents, sélection, mixages, albums, filtres par style (hip-hop, afro, électro, pop, jazz, rock, dance, autres).
- **Recherche** par titre, auteur, album ou tag, avec tri.
- **Lecteur persistant** en bas de l'écran : la musique continue quand on change de page.
- **Forme d'onde** de chaque morceau : sur les cartes et dans le lecteur, où un clic déplace la lecture.
- **Page d'une piste** (`/t/…`) avec écoute, téléchargement et commentaires, partageable par un lien.

### Partager en gardant le contrôle
- Trois visibilités : **Privé** (par défaut), **Amis choisis**, **Public**.
- Liste des personnes qui ont accès, et **retrait d'un accès** en un clic.
- **Télécharger** une piste seulement si l'on a le droit de l'écouter.
- **Playlists** privées, partagées avec des amis ou publiques.

### Réseau social
- **Amis** : recherche de profils par nom, invitations, acceptation, refus, retrait, blocage.
- **Fil d'activité** des amis et des artistes suivis.
- **S'abonner** à un artiste sans être son ami.
- **Commentaires** sur les pistes, selon les droits d'écoute.
- **Messagerie** entre amis, avec des « cartes musicales » pour envoyer une piste.
- **Notifications** : cloche avec pastille, et compteurs dans le menu.

### Créer
- **Studio de mixage** à deux platines (tempo, égaliseur, effets, scratch), avec enregistrement du mix.
- **Remix** de la piste d'un autre membre avec son autorisation, et **crédits** qu'on ne peut pas modifier.
- **Onglet Audio** : lecture, vitesse, et visuels Butterchurn qui suivent la musique.

### Compte et modération
- Paramètres : profil, mot de passe, confidentialité, choix des notifications, suppression du compte.
- Signalements et **administration** (contenus publics uniquement, jamais les fichiers privés).
- Thème clair et sombre ; site utilisable sur téléphone.

---

## Captures d'écran

| Explorer et lecteur avec forme d'onde | Page d'une piste et commentaires |
|---|---|
| ![Explorer et lecteur](docs/captures/explorer-lecteur.png) | ![Page d'une piste](docs/captures/piste-commentaires.png) |
| **Visibilité et partage d'une piste** | **Fil d'activité des amis** |
| ![Fenêtre de partage](docs/captures/partage.png) | ![Fil d'activité](docs/captures/fil-activite.png) |
| **Partage d'une playlist** | **Studio de mixage** |
| ![Partage d'une playlist](docs/captures/partage-playlist.png) | ![Studio de mixage](docs/captures/studio.png) |

---

## Architecture et technologies

```
TP_WEB/
├── frontend-starter/     Site Angular 22 (composants autonomes, signaux)
├── backend/              API REST Node.js : Express 5, Mongoose 9
│   ├── src/routes/       Routes par domaine (public, bibliothèque, social, messages, mixages…)
│   ├── src/models/       Schémas MongoDB
│   ├── src/migrations/   Migrations réversibles 001 à 005
│   ├── scripts/          Sauvegarde, migrations, rôle admin, base de démonstration
│   └── test/             Tests d'intégration (node --test)
├── tests-navigateur/     Recette de bout en bout dans Chrome
└── docs/captures/        Captures d'écran du README
```

| Partie | Technologies |
|---|---|
| **Site** | Angular 22, TypeScript, RxJS, icônes Lucide, Web Audio API (AudioWorklet), Butterchurn (visuels) |
| **API** | Node.js 22+, Express 5, Multer (envoi de fichiers), JSON Web Token, bcrypt |
| **Base de données** | MongoDB Atlas, Mongoose 9, pagination par agrégation |
| **Tests** | `node --test` (serveur), Vitest (site), Chrome sans fenêtre et muet piloté par le protocole DevTools (recette) |

**Le principe de sécurité central** : une seule règle d'accès côté serveur. Une piste est lisible par son propriétaire, par tout le monde si elle est publique, ou par une personne à qui l'accès a été donné. Cette règle est vérifiée **à chaque requête** : liste, recherche, fichier audio, pochette, téléchargement, commentaires. Le site ne fait qu'afficher.

---

## Installation et lancement

**Prérequis :**
- Node.js 22 ou plus récent ;
- un compte [MongoDB Atlas](https://www.mongodb.com/atlas). La procédure est dans [`ATLAS_SETUP.md`](ATLAS_SETUP.md) ;
- Git.

### 1. Récupérer le projet

```bash
git clone https://github.com/Serena-Noubessi/TP_WEB.git
cd TP_WEB
```

### 2. Configurer et démarrer l'API

```bash
cd backend
cp .env.example .env      # sous Windows PowerShell : copy .env.example .env
```

Dans `.env`, renseigner :
- `MONGODB_URI` : l'adresse de la base Atlas ;
- `JWT_SECRET` : une longue chaîne aléatoire.

Ce fichier n'est jamais envoyé sur GitHub.

```bash
npm install
npm run migrate           # met la base à jour (migrations 001 à 005)
npm start                 # API sur http://localhost:3000
```

### 3. Démarrer le site (dans un second terminal)

```bash
cd frontend-starter
npm install
npm start                 # site sur http://localhost:4200
```

Ouvrir http://localhost:4200, puis créer un compte.

---

## Démonstration avec des comptes prêts à l'emploi

Une base de démonstration séparée (`most-vibe-demo`) contient 3 comptes et 9 pistes. La vraie base n'est pas touchée.

```bash
cd backend
npm run demo:seed         # une seule fois : crée la base de démonstration
npm run demo:start        # API de démonstration sur le port 3001
```

Dans un second terminal, depuis la racine du projet :

```bash
cd frontend-starter && npx ng build && cd ..
node tests-navigateur/serveur-test.mjs   # site sur http://localhost:4300
```

| Compte | Email | Mot de passe |
|---|---|---|
| Alice | `alice@mostvibe.test` | `MotDePasse123` |
| Bob | `bob@mostvibe.test` | `MotDePasse123` |
| Chloé | `chloe@mostvibe.test` | `MotDePasse123` |

`npm run demo:reset` remet la démonstration dans son état de départ.

---

## Tests

| Niveau | Commande | Résultat |
|---|---|---|
| **Serveur** : intégration avec la vraie API et MongoDB, sur des bases de test séparées | `cd backend && npm test` | **42 / 42** ✅ |
| **Site** : tests unitaires Angular (Vitest) | `cd frontend-starter && npm test` | **61 / 61** ✅ |
| **Recette navigateur** : parcours complets avec les 3 comptes de démonstration, Chrome sans fenêtre et muet | `node tests-navigateur/run-all.mjs` | **234 / 234** ✅ |

Exemples de ce que vérifie la recette :
- une piste privée n'apparaît jamais dans la recherche ;
- quand Alice donne l'accès à Bob, Bob peut écouter, et Chloé reçoit un refus `403` ;
- quand Alice retire l'accès, Bob est refusé immédiatement ;
- sur une piste privée, le téléchargement est refusé à un visiteur (`401`).

Détail : [`TESTS_MOST_VIBE.md`](TESTS_MOST_VIBE.md) et [`tests-navigateur/RESULTATS.md`](tests-navigateur/RESULTATS.md).

---

## Documentation

| Document | Contenu |
|---|---|
| [`REPORT.md`](REPORT.md) | **Rapport du projet** : fonctionnalités, interfaces, choix techniques, découpage du travail, résultats des tests |
| [`API_CONTRACT.md`](API_CONTRACT.md) | Toutes les routes de l'API : méthode, URL, authentification, corps, réponses, erreurs |
| [`LIVRABLES_MOST_VIBE.md`](LIVRABLES_MOST_VIBE.md) | Résumé des changements, services à configurer, étapes de mise en ligne |
| [`TESTS_MOST_VIBE.md`](TESTS_MOST_VIBE.md) | Chaque fonctionnalité reliée aux tests qui la vérifient |
| [`RAPPORT_IA.md`](RAPPORT_IA.md) | Journal daté du travail avec l'assistant IA |
| [`ATLAS_SETUP.md`](ATLAS_SETUP.md) | Créer la base MongoDB Atlas |
| [`SUJET_ETUDIANT_TP1.md`](SUJET_ETUDIANT_TP1.md), [`TP2`](SUJET_ETUDIANT_TP2.md), [`TP3`](SUJET_ETUDIANT_TP3.md) | Sujets des séances |

---

<div align="center">

M1 MIAGE · 2026-2027 · Projet réalisé avec l'aide d'un assistant IA (voir <a href="RAPPORT_IA.md">RAPPORT_IA.md</a>)

</div>
