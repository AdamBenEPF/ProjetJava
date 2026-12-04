# Planning Repas

Application web de **planification de repas** réalisée dans le cadre du cours Java / Spring Boot (EPF 5A).

Un utilisateur crée son compte, choisit son régime alimentaire, puis :

- parcourt un **catalogue de recettes** (filtrable par régime et par type de repas) avec leurs valeurs nutritionnelles ;
- crée ses propres recettes ou en **fait générer par l'IA** (API Groq) selon ses critères ;
- remplit son **planning de la semaine** (petit-déjeuner, midi, soir) et suit le total de calories / macros ;
- génère la **liste de courses** de la semaine, calculée à partir des ingrédients des recettes planifiées ;
- **exporte** son planning (CSV, agenda `.ics`, texte, PDF) et sa liste de courses (CSV, checklist, PDF).

Une courte vidéo d'introduction présente l'application à la première visite (elle peut être relancée depuis le menu utilisateur).

## Sommaire

1. [Architecture](#architecture)
2. [Prérequis](#prérequis)
3. [Lancer le projet](#lancer-le-projet)
4. [Comptes de démonstration](#comptes-de-démonstration)
5. [Déploiement sur une VM (Azure)](#déploiement-sur-une-vm-azure)
6. [Documentation détaillée](#documentation-détaillée)

## Architecture

```
skeleton-web-app-school/
├── back-app/back-app/   # API REST Spring Boot 4 (Java 17) + docker-compose de la base PostgreSQL
├── front-skeleton/      # Application Angular 17 (composants standalone, Angular Material, Bootstrap)
└── img-readme/          # Images de l'ancien tutoriel d'installation
```

```
 Navigateur                 Front Angular              Back Spring Boot             PostgreSQL (Docker)
 localhost:4200  ───────▶   ng serve (proxy /api) ───▶  localhost:8080/api   ───▶    localhost:5432
                                                              │
                                                              └──▶ API Groq (génération de recettes par l'IA)
```

| Couche           | Technologies                                                                 | Port   |
| ---------------- | ---------------------------------------------------------------------------- | ------ |
| Base de données  | PostgreSQL 17 dans un conteneur Docker, schéma géré par **Flyway**           | `5432` |
| Back             | Spring Boot 4, Spring Data JPA, Flyway, WebClient (appels Groq)              | `8080` |
| Front            | Angular 17, Angular Material, Bootstrap 5, RxJS                              | `4200` |

En développement, le front appelle `/api/...` et `ng serve` redirige ces appels vers `http://localhost:8080` grâce à `front-skeleton/proxy.conf.json` : pas de problème de CORS.

## Prérequis

| Outil              | Version conseillée     | Installation                                                                 |
| ------------------ | ---------------------- | ---------------------------------------------------------------------------- |
| Docker Desktop     | récente                | https://docs.docker.com/get-docker/                                          |
| Java (JDK)         | **17** ou plus         | depuis IntelliJ (*File > Project Structure > SDK > Download JDK*) ou https://adoptium.net |
| Node.js            | 18.13+ ou 20 (LTS)     | https://nodejs.org/en/download                                               |
| Angular CLI        | 17                     | `npm install -g @angular/cli` (facultatif, `npm start` suffit)               |
| IntelliJ IDEA      | Ultimate (licence étudiante gratuite) — ou VS Code | https://www.jetbrains.com/fr-fr/idea/download/        |

Maven n'a pas besoin d'être installé : le projet contient le wrapper `mvnw`.

Pour la génération par l'IA, il faut une clé d'API Groq (gratuite) : https://console.groq.com/keys. Sans clé, toute l'application fonctionne sauf les boutons « IA ».

## Lancer le projet

Il faut **trois terminaux** (ou deux terminaux + l'IDE), un par brique, lancés **dans cet ordre** : base de données → back → front.

### 1. Base de données (Docker)

Démarre **Docker Desktop**, puis :

```bash
cd back-app/back-app
```

La première fois, crée le fichier `.env` dans ce dossier (il n'est pas versionné) :

```dotenv
DATABASE_NAME=
DATABASE_USER=
DATABASE_PASSWORD=
DATABASE_PORT=
GROQ_API_KEY=
```

> Les identifiants de la base doivent correspondre à ceux de `src/main/resources/application.yaml` (`default-database` / `root` / `toor`).

Lance ensuite le conteneur PostgreSQL :

```bash
docker compose up
```

Laisse ce terminal ouvert (ou utilise `docker compose up -d` pour le lancer en arrière-plan). La base est prête quand le log affiche `database system is ready to accept connections`.

### 2. Back (Spring Boot)

Dans un **deuxième terminal**, toujours dans `back-app/back-app` :

```bash
# macOS / Linux : charge les variables du .env (dont GROQ_API_KEY) puis lance le back
set -a && source .env && set +a
./mvnw spring-boot:run
```

```powershell
# Windows (PowerShell) : définir la clé puis lancer le back
$env:GROQ_API_KEY="ta_cle_groq"
.\mvnw.cmd spring-boot:run
```

On peut aussi lancer la classe `BackAppApplication` depuis l'IDE :
- **IntelliJ** : ouvre le dossier `back-app/back-app`, installe le plugin [EnvFile](https://plugins.jetbrains.com/plugin/7861-envfile) et ajoute le fichier `.env` dans la configuration de lancement ;
- **VS Code** : la configuration `BackAppApplication` de `.vscode/launch.json` charge déjà le `.env`.

Au démarrage, **Flyway crée les tables et insère les données de démonstration** automatiquement. Le back est prêt quand le log affiche `Started BackAppApplication` ; il répond sur http://localhost:8080/api/recipes.

### 3. Front (Angular)

Dans un **troisième terminal** :

```bash
cd front-skeleton
npm install      # uniquement la première fois (ou après une modification de package.json)
npm run start
```

Ouvre ensuite **http://localhost:4200**.

### Arrêter le projet

- Front et back : `Ctrl + C` dans leur terminal.
- Base : `Ctrl + C` puis `docker compose down` dans `back-app/back-app`. Les données sont conservées dans le volume Docker `postgres_data`.
- Pour **repartir d'une base vide** (les migrations Flyway seront rejouées au prochain lancement du back) : `docker compose down -v`.


## Déploiement sur une VM (Azure)

En production, toute l'application tourne dans Docker (`docker-compose.prod.yml`) et n'expose qu'**un seul port, `8080`** :

```
 Navigateur ──▶ :8080 nginx (front Angular compilé) ──/api──▶ back Spring Boot ──▶ PostgreSQL
```

Le back et la base ne sont pas accessibles depuis l'extérieur. Sur Azure, il suffit d'ouvrir les ports `22` (SSH) et `8080` dans le groupe de sécurité réseau.

### Déploiement automatique (Ansible, depuis sa machine)

```bash
cd deploy
cp secrets.example.yml secrets.yml   # puis remplir (non versionné)
ansible-playbook -i inventory.ini playbook.yml --ask-become-pass   # + --ask-pass si connexion SSH par mot de passe
```

Le playbook installe Docker, crée un swap de 4 Go (nécessaire pour compiler Angular sur une petite VM), envoie le code local, écrit le `.env`, lance les conteneurs puis vérifie que l'API répond. Adapter l'IP, l'utilisateur ou la clé SSH dans `deploy/inventory.ini`.

### Déploiement manuel (sur la VM)

```bash
cd skeleton-web-app-school
nano .env    # DATABASE_NAME, DATABASE_USER, DATABASE_PASSWORD, GROQ_API_KEY
docker compose -f docker-compose.prod.yml up -d --build
docker compose -f docker-compose.prod.yml logs -f back   # attendre "Started BackAppApplication"
```

L'application est alors disponible sur `http://<IP_DE_LA_VM>:8080`.

> Le mot de passe de la base n'est pris en compte qu'à la **création** du volume `postgres_data` : pour le changer ensuite, il faut repartir d'une base vide (`docker compose -f docker-compose.prod.yml down -v`).

## Documentation détaillée

- [Back — API Spring Boot](back-app/back-app/README.md) : configuration, modèle de données, migrations, liste complète des routes, IA.
- [Front — Angular](front-skeleton/README.md) : pages, architecture, routes du back utilisées, exports.
