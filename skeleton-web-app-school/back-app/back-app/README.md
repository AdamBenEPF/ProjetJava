# Back — API Planning Repas (Spring Boot)

API REST qui gère les utilisateurs, les recettes, les ingrédients, le planning des repas et les listes de courses,
et qui génère des recettes grâce à l'IA (API Groq). Elle est consommée par le front Angular (`../../front-skeleton`).

- Java 17, Spring Boot 4 (Spring Web MVC, Spring Data JPA, WebFlux pour le client HTTP)
- PostgreSQL 17 lancé avec Docker Compose
- Flyway pour le schéma et les données de démonstration
- `spring-security-crypto` (BCrypt) déclaré dans le `pom.xml`, mais plus utilisé par le code actuel (voir [Limites connues](#limites-connues))

## Lancement

Toutes les commandes se lancent depuis **ce dossier** (`back-app/back-app`).

### 1. Fichier `.env`

Le fichier `.env` n'est pas versionné : crée-le la première fois.

```dotenv
DATABASE_NAME=
DATABASE_USER=
DATABASE_PASSWORD=
DATABASE_PORT=
GROQ_API_KEY=
```

| Variable            | Utilisée par           | Rôle                                                                                             |
| ------------------- | ---------------------- | ------------------------------------------------------------------------------------------------ |
| `DATABASE_NAME`     | `docker-compose.yml`   | Nom de la base créée dans le conteneur. Doit valoir `default-database` (voir `application.yaml`). |
| `DATABASE_USER`     | `docker-compose.yml`   | Utilisateur PostgreSQL. Doit valoir `root`.                                                      |
| `DATABASE_PASSWORD` | `docker-compose.yml`   | Mot de passe PostgreSQL. Doit valoir `toor`.                                                     |
| `GROQ_API_KEY`      | le back                | Clé d'API Groq (https://console.groq.com/keys). Facultative : sans elle, seules les routes `/api/ai/*` répondent `503`. |

### 2. Base de données

```bash
docker compose up        # ou "docker compose up -d" pour libérer le terminal
```

Cela démarre le conteneur `api_database` (image `postgres:17`) sur le port `5432`. Les données sont stockées dans le volume
`postgres_data` et survivent à un `docker compose down`. Pour tout effacer : `docker compose down -v`.

### 3. Back

Dans un autre terminal :

```bash
# macOS / Linux
set -a && source .env && set +a   # rend GROQ_API_KEY visible par le back
./mvnw spring-boot:run
```

```powershell
# Windows (PowerShell)
$env:GROQ_API_KEY="ta_cle_groq"
.\mvnw.cmd spring-boot:run
```

Depuis un IDE, lance la classe `com.squadz.back_app.BackAppApplication` en lui donnant le fichier `.env`
(plugin [EnvFile](https://plugins.jetbrains.com/plugin/7861-envfile) sous IntelliJ ; déjà configuré dans `.vscode/launch.json` sous VS Code).

Le back écoute sur **http://localhost:8080**. Test rapide : http://localhost:8080/api/recipes doit renvoyer une liste JSON.

Autres commandes utiles :

```bash
./mvnw clean package     # compile, lance les tests et produit target/back-app-0.0.1-SNAPSHOT.jar
./mvnw test              # lance uniquement les tests (la base doit être démarrée)
```

## Configuration (`src/main/resources/application.yaml`)

| Clé                                | Valeur                                         | Pourquoi                                                                          |
| ---------------------------------- | ---------------------------------------------- | --------------------------------------------------------------------------------- |
| `spring.datasource.*`              | `jdbc:postgresql://localhost:5432/default-database`, `root` / `toor` | Connexion à la base du `docker-compose.yml`.                |
| `spring.jpa.hibernate.ddl-auto`    | `validate`                                     | Hibernate ne modifie jamais le schéma : il vérifie seulement qu'il correspond aux entités. Le schéma est géré par Flyway. |
| `spring.jpa.show-sql`              | `true`                                         | Affiche les requêtes SQL dans la console.                                         |
| `spring.flyway.baseline-on-migrate`| `true`                                         | Permet de démarrer sur une base déjà existante.                                   |
| `spring.web.error.include-message` | `always`                                       | Renvoie au front le message des erreurs (ex. « Cet email est déjà utilisé. »).    |
| `groq.api.key`                     | `${GROQ_API_KEY:}`                             | Clé lue dans l'environnement ; vide par défaut.                                   |
| `groq.api.url`                     | `https://api.groq.com/openai/v1`               | API compatible OpenAI ; modèle utilisé : `openai/gpt-oss-20b`.                    |

## Architecture du code

```
src/main/java/com/squadz/back_app
├── BackAppApplication.java   # point d'entrée Spring Boot
├── controllers/              # routes REST (/api/...)
├── services/                 # logique métier (dont AiMealService pour les appels à Groq)
├── DAO/                      # interfaces Spring Data JPA (repositories)
├── models/                   # entités JPA (User, Recipe, Ingredient, RecipeIngredient, MealPlan, ShoppingList)
└── DTO/                      # objets échangés avec le front (inscription, connexion, création de recette...)

src/main/resources
├── application.yaml
└── db/migration/             # scripts Flyway, exécutés automatiquement au démarrage
    ├── V1__create_tables.sql          # création des tables
    ├── V2__insert_default_data.sql    # utilisateurs, recettes, ingrédients et planning de démo
    └── V3__hash_default_passwords.sql # remplace les mots de passe de démo par leur hash BCrypt
```

Chaque requête suit le chemin **controller → service → DAO → base**. Les controllers acceptent les appels de toutes
origines (`@CrossOrigin`), ce qui permet aussi d'utiliser le front buildé sans proxy.

> Pour faire évoluer le schéma, **n'édite jamais une migration déjà appliquée** : ajoute un nouveau fichier
> `V4__description.sql`. Flyway refuse de démarrer si une migration existante a été modifiée (dans ce cas, en local :
> `docker compose down -v` pour repartir d'une base vide).

## Modèle de données

```
users ─────────┬──< meal_plans >──── recipes ───< recipe_ingredients >─── ingredients
               └──< shopping_lists
```

| Table                | Colonnes principales                                                             | Remarques                                                         |
| -------------------- | -------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| `users`              | `id`, `name`, `email` (unique), `password`, `diet_preference`                    | Mot de passe stocké en clair par le code actuel.                  |
| `recipes`            | `id`, `title`, `meal_type`, `diet_type`, `calories`, `proteins`, `carbs`, `fats` |                                                                   |
| `ingredients`        | `id`, `name`, `unit`                                                             | Partagés entre les recettes.                                      |
| `recipe_ingredients` | `recipe_id`, `ingredient_id`, `quantity`                                         | Clé primaire composée ; supprimé en cascade avec la recette.      |
| `meal_plans`         | `id`, `user_id`, `recipe_id`, `date`, `moment_repas`                             | Un repas planifié ; supprimé en cascade avec l'utilisateur.       |
| `shopping_lists`     | `id`, `user_id`, `date_generation`                                               | Seule la date de génération est stockée (le contenu est calculé par le front). |

Valeurs attendues :

- régime (`diet_preference`, `diet_type`) : `Omnivore`, `Vegetarian`, `Vegan` ;
- type / moment de repas (`meal_type`, `moment_repas`) : `Breakfast`, `Lunch`, `Dinner`.

Comptes de démonstration : `alice@example.com` et `thomas@example.com`. Leur mot de passe (`password123`) est haché par V3, ce qui les rend inutilisables avec le code actuel : crée un compte via `/auth/register` (voir [Limites connues](#limites-connues)).

## Routes de l'API

Toutes les routes sont préfixées par `/api`. Les erreurs utilisent les codes HTTP standards et un corps JSON contenant `message`.

### Authentification — `/api/auth`

| Méthode | Route                          | Corps / paramètres                                   | Réponse                                                            |
| ------- | ------------------------------ | ---------------------------------------------------- | ------------------------------------------------------------------ |
| POST    | `/auth/register`               | `{ name, email, password, dietPreference }`          | `201` + utilisateur (sans mot de passe). `400` si champ manquant, `409` si l'email existe. |
| POST    | `/auth/login`                  | `{ email, password }`                                | Utilisateur connecté. `401` si identifiants invalides.             |
| POST    | `/auth/login-init-meals`       | `?dietType=`                                         | Génère et enregistre ~20 recettes par l'IA pour ce régime.         |

### Utilisateurs — `/api/users`

| Méthode | Route          | Corps                          | Réponse                                                                 |
| ------- | -------------- | ------------------------------ | ----------------------------------------------------------------------- |
| GET     | `/users`       |                                | Liste des utilisateurs.                                                 |
| GET     | `/users/{id}`  |                                | Utilisateur, `404` s'il n'existe pas.                                   |
| POST    | `/users`       | entité `User`                  | Utilisateur créé (préférer `/auth/register`, qui vérifie les champs et l'unicité de l'email). |
| PUT     | `/users/{id}`  | `{ name, dietPreference }`     | Utilisateur mis à jour.                                                 |
| DELETE  | `/users/{id}`  |                                | `200`. Planning et listes de courses supprimés en cascade.              |

### Recettes et ingrédients

| Méthode | Route                              | Corps / paramètres                                                                                     | Réponse                                         |
| ------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------ | ----------------------------------------------- |
| GET     | `/recipes`                         | `?dietType=&mealType=` (facultatifs)                                                                   | Recettes avec leurs ingrédients.                |
| POST    | `/recipes`                         | `{ title, mealType, dietType, calories, proteins, carbs, fats, ingredients: [{ ingredientId, quantity }] }` | `201` + recette créée avec ses ingrédients. |
| GET     | `/recipes/{recipeId}/ingredients`  |                                                                                                        | Ingrédients et quantités de la recette.         |
| GET     | `/ingredients`                     |                                                                                                        | Tous les ingrédients.                           |
| POST    | `/ingredients`                     | `{ name, unit }`                                                                                       | Ingrédient créé.                                |

### Planning — `/api/meal-plans`

| Méthode | Route                         | Corps                                         | Réponse                         |
| ------- | ----------------------------- | --------------------------------------------- | ------------------------------- |
| GET     | `/meal-plans/user/{userId}`   |                                               | Repas planifiés de l'utilisateur. |
| POST    | `/meal-plans`                 | `{ userId, recipeId, date, momentRepas }`     | Repas planifié créé.            |
| DELETE  | `/meal-plans/{id}`            |                                               | `200`.                          |

### Listes de courses — `/api/shopping-lists`

| Méthode | Route                                | Réponse                                             |
| ------- | ------------------------------------ | --------------------------------------------------- |
| GET     | `/shopping-lists/user/{userId}`      | Listes générées par l'utilisateur (dates).          |
| POST    | `/shopping-lists/generate/{userId}`  | Enregistre une nouvelle génération (date du jour).  |
| DELETE  | `/shopping-lists/{id}`               | `200`.                                              |

### IA — `/api/ai`

Ces routes appellent l'API Groq et **enregistrent directement** les recettes générées (avec leurs ingrédients) en base.
Elles répondent `503` si `GROQ_API_KEY` n'est pas définie.

| Méthode | Route                       | Corps / paramètres                                                                                   | Réponse                                         |
| ------- | --------------------------- | ---------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| POST    | `/ai/personalized`          | `{ dietType, mealType, targetCalories, targetProteins, mandatoryIngredient, preferences }`           | Une recette générée selon ces critères.         |
| POST    | `/ai/generate-and-save`     | `?dietType=`                                                                                         | ~20 recettes variées pour ce régime.            |
| GET     | `/ai/suggest`               | `?dietType=`                                                                                         | Idem `generate-and-save`.                       |
| GET     | `/ai/suggest-batch`         | `?dietType=`                                                                                         | Idem `generate-and-save`.                       |
| POST    | `/ai/plan-suggested-meal`   | `?userId=&recipeId=&date=AAAA-MM-JJ&momentRepas=`                                                    | Ajoute la recette au planning de l'utilisateur. |

