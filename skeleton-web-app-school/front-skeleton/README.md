# Front — Planning Repas (Angular 17)

Application Angular en **composants standalone**, organisée par feature, qui consomme l'API REST Spring Boot.

Il fait partie du projet **Planning Repas** : voir le [README principal](../README.md) pour la présentation générale
et le [README du back](../back-app/back-app/README.md) pour l'API.

## Installation et lancement

### Prérequis

- **Node.js** 18.13+ ou 20 (LTS) : https://nodejs.org/en/download
- (Facultatif) **Angular CLI** 17 : `npm install -g @angular/cli` — `npm run start` utilise la version installée dans le projet.
- La **base de données et le back doivent être démarrés avant le front** : toutes les données viennent de l'API.

### Ordre de lancement

```bash
# 1. Base de données (terminal 1)
cd back-app/back-app
docker compose up

# 2. Back Spring Boot (terminal 2, même dossier)
set -a && source .env && set +a      # macOS / Linux : charge GROQ_API_KEY
./mvnw spring-boot:run               # Windows : .\mvnw.cmd spring-boot:run

# 3. Front Angular (terminal 3)
cd front-skeleton
npm install                          # uniquement la première fois
npm run start
```

Le front est alors disponible sur **http://localhost:4200** (rechargement automatique à chaque modification du code).
Le détail de la configuration de la base et du `.env` est dans le [README principal](../README.md#lancer-le-projet).

### Commandes

| Commande        | Usage                                                                                   |
| --------------- | --------------------------------------------------------------------------------------- |
| `npm install`   | Installe les dépendances (`node_modules/`).                                             |
| `npm run start` | Front sur `http://localhost:4200`, branché sur le back (`/api` → `localhost:8080` via `proxy.conf.json`, donc pas de souci de CORS). |
| `npm run build` | Build de production (`dist/`), qui appelle directement `http://localhost:8080/api`.     |
| `npm run watch` | Build de développement relancé à chaque modification.                                   |
| `npm test`      | Tests unitaires (Karma / Jasmine).                                                      |

La génération par l'IA nécessite la variable `GROQ_API_KEY` côté back ; sans elle, le reste de l'application fonctionne.

> ⚠️ Lance toujours le front avec `npm run start` (ou `ng serve`) : c'est ce qui active le proxy `/api`. Si le back
> n'est pas démarré, l'application affiche « Impossible de joindre le serveur. Vérifiez que le back est démarré. »

## Pages de l'application

| URL             | Page               | Contenu                                                                                                  |
| --------------- | ------------------ | -------------------------------------------------------------------------------------------------------- |
| `/connexion`    | Connexion          | Email + mot de passe. Accessible uniquement déconnecté.                                                  |
| `/inscription`  | Inscription        | Nom, email, mot de passe, régime alimentaire. Connecte directement après la création du compte.         |
| `/`             | Accueil            | Raccourcis vers les fonctionnalités et repas prévus aujourd'hui.                                        |
| `/recettes`     | Recettes           | Catalogue filtrable (régime, type de repas, recherche), détail d'une recette, création manuelle, génération par l'IA, « Remplir avec l'IA ». |
| `/planning`     | Planning           | Semaine du lundi au dimanche, 3 repas par jour ; ajout / remplacement / retrait d'un repas, bilan nutritionnel de la semaine, exports. |
| `/courses`      | Liste de courses   | Ingrédients des repas planifiés additionnés pour la semaine, cases à cocher, progression, exports.       |
| `/preferences`  | Préférences        | Modification du nom et du régime, suppression du compte.                                                 |

Toutes les pages sauf la connexion et l'inscription sont protégées par `authGuard` : un utilisateur non connecté est
redirigé vers `/connexion`. La session est conservée dans le `localStorage` du navigateur et resynchronisée avec le
back au démarrage.

Une **vidéo d'introduction** animée est jouée à la première visite de chaque session ; elle peut être relancée depuis le
menu utilisateur (« Revoir l'intro »).

## Architecture

```
src/app
├── app.config.ts / app.routes.ts   # bootstrap standalone, routes en lazy loading
├── core/                           # logique non visuelle
│   ├── api/                        # contrat JSON du back (api.model) et conversions vers les modèles du front (api.mappers)
│   ├── models/                     # interfaces TypeScript utilisées par les composants
│   ├── services/                   # HttpClient (auth, recipe, meal-plan, shopping-list, préférences) + état (semaine) + export
│   ├── interceptors/               # traduction des erreurs HTTP
│   ├── guards/                     # pages réservées aux utilisateurs connectés
│   └── utils/                      # dates, téléchargement de fichiers
├── layout/                         # navbar, user-menu (profil, déconnexion, revoir l'intro)
├── shared/                         # composants et pipes réutilisables
│   ├── components/                 # page-header, loading/error/empty-state, diet-badge,
│   │                               # nutrition-summary, export-menu, week-navigator
│   └── pipes/                      # regimeLabel, typeRepasLabel
└── features/
    ├── auth/                       # login-page, register-page, formulaires, validateurs
    ├── intro/                      # vidéo d'introduction et ses scènes animées
    ├── home/                       # home-page, feature-card, today-meals
    ├── recipes/                    # recipes-page, recipe-filters, recipe-card, recipe-detail-dialog,
    │                               # recipe-form-dialog, ingredient-form-row, recipe-generate-dialog,
    │                               # recipe-ingredients-list
    ├── planning/                   # planning-page, week-summary, week-calendar, day-column,
    │                               # meal-slot, recipe-picker-dialog
    ├── shopping-list/              # shopping-list-page, shopping-progress, shopping-list-items,
    │                               # shopping-list-item
    └── preferences/                # preferences-page, profile-section
```

Les pages (`*-page`) chargent les données et gèrent l'état ; les autres composants ne reçoivent que des `@Input` et émettent des `@Output`.

## Routes du back utilisées

Toutes les routes sont préfixées par `/api` (voir `environment.apiUrl`). Les services convertissent les valeurs du back
(`"Vegetarian"`, `"Lunch"`…) vers celles du front (`VEGETARIEN`, `MIDI`…) dans `core/api/api.mappers.ts`.

| Méthode | Route | Utilisée par |
| ------- | ----- | ------------ |
| POST | `/api/auth/login` | Connexion |
| POST | `/api/auth/register` | Inscription |
| GET | `/api/users/{id}` | Resynchronisation de la session au démarrage (déconnexion si le compte n'existe plus) |
| PUT | `/api/users/{id}` | Préférences (nom, régime) |
| DELETE | `/api/users/{id}` | Préférences : « Supprimer mon compte » (planning et listes supprimés en cascade) |
| GET | `/api/recipes` | Catalogue, choix d'une recette pour le planning, planning (recettes des repas) |
| POST | `/api/recipes` | Création manuelle d'une recette |
| GET / POST | `/api/ingredients` | Création d'une recette : réutilise les ingrédients existants, crée les autres |
| POST | `/api/ai/personalized` | Génération d'une recette par l'IA (enregistrée directement par le back) |
| POST | `/api/ai/generate-and-save` | Recettes : « Remplir avec l'IA » (une vingtaine de recettes pour un régime) |
| GET | `/api/recipes/{id}/ingredients` | Ingrédients de la recette générée par l'IA |
| GET | `/api/meal-plans/user/{userId}` | Planning, repas du jour, liste de courses |
| POST | `/api/meal-plans` | Ajout d'un repas au planning |
| DELETE | `/api/meal-plans/{id}` | Retrait / remplacement d'un repas |
| GET | `/api/shopping-lists/user/{userId}` | Date de la dernière liste de courses générée |
| POST | `/api/shopping-lists/generate/{userId}` | Bouton « Générer la liste » |
| DELETE | `/api/shopping-lists/{id}` | Suppression des générations précédentes |

Le back n'enregistre que la date de génération d'une liste de courses : les articles sont calculés côté front
en additionnant les ingrédients des recettes planifiées sur la semaine.

## Exports

- **Planning** : CSV (Excel, séparateur `;`), agenda `.ics` (importable dans Google Agenda / Outlook), texte, impression / PDF.
- **Liste de courses** : CSV, checklist `.txt`, impression / PDF.

Les exports sont générés côté navigateur à partir des données déjà chargées. Les articles cochés de la liste de courses sont mémorisés dans le navigateur (par utilisateur et par semaine).
