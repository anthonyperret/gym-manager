# gym-manager — Backend API

API REST type SaaS pour la gestion d'une salle de sport (activités, cours, participants, utilisateurs...). C'est le backend uniquement.

## Stack

- **Runtime** : Node.js + TypeScript (ES2023, `nodenext`)
- **Framework** : NestJS 11
- **ORM** : TypeORM 0.3 + driver `pg`, naming strategy snake_case
- **Base de données** : PostgreSQL 16 (via Docker Compose)
- **Auth** : `@nestjs/passport` + `@nestjs/jwt`, stratégies `local` (email/password) + `jwt` (Bearer)
- **Hash** : `bcrypt` (rounds = 10)
- **Validation** : `class-validator` + `class-transformer`, `ValidationPipe` global
- **Doc API** : `@nestjs/swagger` (plugin CLI auto-annote les DTOs), UI sur `/api`
- **Config** : `@nestjs/config` (`ConfigModule` global)
- **Tests** : Jest (unit `*.spec.ts` dans `src/`, e2e dans `test/`)
- **Lint/Format** : ESLint 9 (flat config, `typescript-eslint` recommendedTypeChecked) + Prettier (`singleQuote`, `trailingComma: all`)

## Commandes

```bash
npm run start:dev      # NestJS en watch mode
npm run start          # NestJS sans watch
npm run build          # nest build → dist/
npm run start:prod     # node dist/main

npm test               # unit tests
npm run test:e2e       # e2e
npm run test:cov       # coverage

npm run lint           # eslint --fix
npm run format         # prettier --write

docker compose up -d   # démarre Postgres (port 5432, db: gymdb, user/pass: admin/admin)
```

Swagger UI : `http://localhost:3000/api`

## Variables d'environnement

Lues par `ConfigService`. Fichier `.env` à la racine (déjà présent en local, **pas versionné**).

- `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` — config Postgres (valeurs alignées avec `docker-compose.yaml`)
- `JWT_SECRET` — clé de signature des tokens (⚠️ à régénérer en prod, valeur dev = placeholder)
- `JWT_EXPIRES_IN` — durée de vie du token (`1d` par défaut)
- `PORT` — optionnel, défaut `3000`

## Architecture

```
src/
├── main.ts                  # bootstrap : ValidationPipe + ClassSerializerInterceptor + Swagger globaux
├── app.module.ts            # racine : Config + TypeORM + UserModule + AuthModule + guards globaux (APP_GUARD)
├── auth/
│   ├── auth.module.ts
│   ├── auth.service.ts      # validateUser (bcrypt.compare) + login (signe le JWT)
│   ├── auth.controller.ts   # POST /auth/login
│   ├── dto/login.dto.ts
│   ├── strategies/
│   │   ├── local.strategy.ts    # vérifie credentials, déclenchée par LocalAuthGuard
│   │   └── jwt.strategy.ts      # vérifie token, exporte JwtPayload + AuthenticatedUser
│   ├── guards/
│   │   ├── local-auth.guard.ts
│   │   ├── jwt-auth.guard.ts    # respecte @Public()
│   │   └── roles.guard.ts       # respecte @Roles()
│   └── decorators/
│       ├── public.decorator.ts       # @Public() bypasse JwtAuthGuard
│       ├── roles.decorator.ts        # @Roles(...UserRole[])
│       └── current-user.decorator.ts # @CurrentUser() injecte AuthenticatedUser
└── user/
    ├── user.module.ts
    ├── user.entity.ts       # entity + enum UserRole (ADMIN, COACH, MEMBER)
    ├── user.service.ts      # CRUD + hash bcrypt + findByEmailWithPassword
    ├── user.controller.ts   # /users + /users/me, @Roles() par endpoint
    └── dto/
        ├── create-user.dto.ts
        ├── update-user.dto.ts        # PartialType(CreateUserDto)
        └── update-profile.dto.ts     # OmitType(UpdateUserDto, ['role'])
```

## Conventions

- **Entities** : suffixe `.entity.ts` (auto-discovery via glob `entities: [__dirname + '/**/*.entity{.ts,.js}']`).
- **IDs** : UUID v4 (`@PrimaryGeneratedColumn('uuid')`). Pas d'auto-increment.
- **Tables** : nom **singulier** (`user`, pas `users`) — défaut TypeORM.
- **Colonnes** : `camelCase` en TS, `snake_case` en SQL via `SnakeNamingStrategy` (`firstName` → `first_name`).
- **`!`** (definite assignment) sur toutes les propriétés d'entity — convention TypeORM standard, propriétés hydratées par le framework.
- **`select: false`** sur les colonnes sensibles (password) → bypass via `addSelect()` dans une `createQueryBuilder` quand nécessaire (cf. `findByEmailWithPassword`).
- **`@Exclude()`** (class-transformer) sur les champs jamais retournés en API + `ClassSerializerInterceptor` global → filtrage automatique des réponses.
- **DTOs** : un par opération (`CreateXDto`, `UpdateXDto`, `UpdateProfileDto`...). Validation via décorateurs class-validator. `forbidNonWhitelisted: true` → tout champ non déclaré est rejeté (400).
- **Controller mince, service épais** : controllers délèguent immédiatement au service, toute logique métier va dans le service.
- **Imports `type`** : utiliser `import type { ... }` pour les types utilisés dans des signatures décorées (sinon erreur TS1272 avec `isolatedModules` + `emitDecoratorMetadata`).

## Auth & permissions

- **Tout est privé par défaut** : `JwtAuthGuard` enregistré globalement via `APP_GUARD` dans `AppModule`.
- Pour ouvrir une route publique : `@Public()` (ex. `/auth/login`).
- Pour restreindre par rôle : `@Roles(UserRole.ADMIN, UserRole.COACH)` — `RolesGuard` global vérifie `req.user.role`.
- Sans `@Roles()`, tout user authentifié passe.
- Récupérer le user courant dans un handler : `@CurrentUser() user: AuthenticatedUser`.
- Codes HTTP : `401` (pas de token / invalide), `403` (token OK mais rôle insuffisant), `400` (validation body), `500` (erreur système).
- Pas de refresh token, pas de register public (cf. memory `project_no_public_register`).

## Mapping endpoints actuels

| Méthode | URL | Accès |
|---|---|---|
| `POST` | `/auth/login` | 🌐 Public |
| `GET` | `/users/me` | 🔒 Authentifié |
| `PATCH` | `/users/me` | 🔒 Authentifié (sans `role`) |
| `POST` | `/users` | 👮 ADMIN, COACH |
| `GET` | `/users` | 👮 ADMIN, COACH |
| `GET` | `/users/:id` | 👮 ADMIN, COACH |
| `PATCH` | `/users/:id` | 👑 ADMIN |
| `DELETE` | `/users/:id` | 👑 ADMIN |

## Notes pour Claude

- L'utilisateur est francophone — répondre en français par défaut.
- `synchronize: true` est actif en dev — pratique mais **à désactiver avant la prod** et passer aux migrations TypeORM.
- Pour ajouter un domaine fonctionnel (ex. `Activity`, `Course`) : créer `src/<feature>/` avec `<feature>.module.ts`, `<feature>.service.ts`, `<feature>.controller.ts`, `<feature>.entity.ts`, `dto/`. Importer le module dans `AppModule`. Auto-discovery TypeORM pour l'entity.
- Pour ajouter `@ApiBearerAuth()` sur les nouveaux controllers protégés (sinon Swagger n'affiche pas le 🔒).
- Pour Swagger : `npm run start:dev` doit être redémarré quand on ajoute/modifie les controllers ou DTOs (le plugin tourne à la compilation).
