# CLAUDE.md — NaturoFiche

## Projet

- **NaturoFiche** : PWA mono-utilisateur d'étude par fiches. Elle ingère un PDF de cours et son PDF d'examen
  (formation naturopathie CMDQ), puis génère un parcours d'étude court (fiches de synthèse + quiz) calé sur un
  délai fixe, en priorisant ce qui tombe à l'examen.
- Philosophie : **l'essentiel pour réussir (seuil 80 %), pas l'exhaustivité**.
- Spec complète et faisant autorité : [cahier-des-charges-app-etude.md](cahier-des-charges-app-etude.md).
- **Un seul cours actif** à la fois. Hébergée sur un serveur OVH derrière un mot de passe (voir Déploiement).
  Clé API Anthropic strictement côté serveur.
- **M1 → M5 livrés** sur F-354 : le périmètre du cahier est complet. Jalons et architecture détaillée :
  [docs/architecture.md](docs/architecture.md).

## Stack

- **Next.js 16** (App Router, RSC) + **React 19** + **TypeScript** strict.
  - Next 16 : le garde d'accès est [src/proxy.ts](src/proxy.ts), **pas** `middleware.ts` (convention validée en M1).
- **Prisma 6** + **MariaDB/MySQL** par l'adaptateur pur JS `@prisma/adapter-mariadb`
  ([src/lib/prisma.ts](src/lib/prisma.ts)) ; base MariaDB 11.4 sur le serveur.
  - `prisma/dev.db` est l'ancienne base SQLite locale (période M1-M5). L'application ne la lit plus ; seul le
    script jetable `scripts/dump-db.mjs` la visait, pour la bascule.
- **Tailwind v4** : config CSS dans [src/app/globals.css](src/app/globals.css), **pas** de `tailwind.config`.
- **shadcn/ui** : style `base-nova`, `@base-ui/react`, icônes lucide, toasts sonner.
  - Le paquet `shadcn` n'est **plus installé** depuis le 11/11/2026 (ses outils tiraient des failles). Sa seule
    feuille utilisée est copiée telle quelle dans [src/app/shadcn-tailwind.css](src/app/shadcn-tailwind.css).
  - Ajouter un composant : `npx shadcn@latest add <nom>`.
- **Surcharges npm** (`overrides` de `package.json`) :
  - `mariadb` 3.5.4 sous l'adaptateur Prisma ;
  - `deepmerge-ts` 8.0.2 sous `@prisma/config` et `minimatch` 11 sous `@typescript-eslint/typescript-estree`
    (failles d'outils de développement, 11/11/2026) ;
  - `effect` 3.22.1 sous `@prisma/config` (CLI prisma, 11/12/2026).
  - Les retirer quand l'amont suit (Prisma 7 avec effect corrigé, typescript-eslint avec minimatch 11).
    `npm audit` doit rester à 0.
- **Design system appliqué**, thème **clair uniquement** : papier chaud + **un seul** vert herbacé.
  - Polices **Geist** (interface), **Source Serif 4** (lecture des fiches), **Geist Mono**.
  - Jetons `oklch` dans [globals.css](src/app/globals.css), composant signature [Chip](src/components/ui/chip.tsx).
  - Source de vérité : [DESIGN.md](DESIGN.md) + [PRODUCT.md](PRODUCT.md).
- **pdf-parse** (v1 épinglé) : extraction du texte (PDF au texte sélectionnable, pas d'OCR).
- **@anthropic-ai/sdk** : ingestion IA branchée ([src/lib/ingest/](src/lib/ingest/)), sorties structurées par
  `output_config.format` ([`runStructured`](src/lib/anthropic.ts)).
  - Depuis le 11/11/2026 : modèles 5.5 et SDK **1.x** (version d'API `2026-10-21`, clé envoyée en
    `Authorization: Bearer`, licence Apache 2.0).
- **react-markdown** + **remark-gfm** : rendu des fiches markdown (tableaux GFM) **côté serveur**
  ([FicheMarkdown](src/components/fiche-markdown.tsx), classe `.fiche-prose`).
- Alias d'import `@/*` → `./src/*` ; utilitaire `cn()` dans [src/lib/utils.ts](src/lib/utils.ts).

## Commandes

```bash
npm run dev          # serveur dev → http://localhost:3000
npm run build        # build prod
npm run start        # serveur prod
npm run lint         # eslint

npx prisma db push                    # appliquer le schéma à la base MariaDB pointée par DATABASE_URL
# prisma/migrations/ = historique de la période SQLite (migration_lock.toml : sqlite), pas rejoué sous MySQL
npx prisma generate                   # régénérer le client après edit du schéma
npx prisma studio                     # explorer la DB
```

- **Node 20+ requis** (Next 16) : `nvm use 20` ou `export PATH="$HOME/.nvm/versions/node/v20.20.2/bin:$PATH"`.
- Pas (encore) de cadre de tests.
- Si le hook `rtk` bloque un `npx`, relancer par `rtk proxy npx …`.

## Architecture : invariants

Rôle de chaque étape, page et route : [docs/architecture.md](docs/architecture.md).

### Pipeline d'ingestion — [src/lib/ingest/](src/lib/ingest/)

- PDF cours + examen → extraction texte → 4 étapes IA, orchestrées par `pipeline.ts` (`runIngestion(courseId)`) :
  `structure`, `answers`, `generate` (Opus), puis `verify` (Sonnet, **modèle distinct** ; une question rejetée est
  signalée « à vérifier » et exclue, **sans bloquer** le cours).
- Tourne **une seule fois par cours** (coût maîtrisé), **en tâche de fond dans le process Node** : l'import lance
  `triggerIngestion` sans attendre la fin et rend la main.
- Il faut donc un **serveur Node persistant** (`next start` / `next dev`). Ça ne survivrait pas en serverless
  (Vercel, Lambda).
- Relançable : `POST /api/course/[id]/ingest?force=1` purge les artefacts M2 et ré-extrait depuis le PDF disque.
  Si le process redémarre en pleine ingestion, le cours reste en `ingestion` : relancer ainsi.
- Heuristiques d'import ([sectioning.ts](src/lib/sectioning.ts), [exam-parse.ts](src/lib/exam-parse.ts)) :
  `stripBoilerplate()` sert **toujours** (le pipeline nettoie le texte avec). `sectionize` et `parseExam` donnent
  une vue immédiate et créent les `examen_officiel` ; le pipeline M2 remplace ensuite ces sections par sa découpe.

### Plan, révision, Q&A

- Rythme **dérivé à chaque rendu, jamais stocké** ([src/lib/plan.ts](src/lib/plan.ts), `computePlan`, pur, sans IA
  ni base) : pas de cron, pas d'écriture à la lecture. `StudyUnit.jourCible`, posé par M2, n'est qu'une
  répartition provisoire.
- Leitner **pur** ([src/lib/leitner.ts](src/lib/leitner.ts)). Les `ReviewItem` cascadent depuis `Question` : la
  purge de ré-ingestion les nettoie sans code dédié. L'examen blanc est **sans état**.
- Q&A avec recherche web (`mode:"cours_web"`) : [src/lib/qa.ts](src/lib/qa.ts) appelle directement
  `anthropic.messages.create` avec `web_search_20250305`, pas `runStructured` (raison : docs/architecture.md, M5).

### Couche IA — [src/lib/anthropic.ts](src/lib/anthropic.ts)

- Trois modèles réglables par env, choisis selon le besoin de jugement :
  - `INGEST_MODEL` (Opus) : découpe adaptative et hiérarchisation des notions, la partie la plus délicate ;
  - `VERIFY_MODEL` (Sonnet) : contre-regard, valide l'unicité et l'ancrage de chaque bonne réponse, signale les
    hallucinations ;
  - `QA_MODEL` (Haiku) : Q&A en direct, plus fréquent.
- `getAnthropic()` est paresseux. La clé ne quitte **jamais** le serveur : **tous les appels IA passent par des
  routes API serveur.**
- `runStructured<T>()`, aide unique :
  - **sortie structurée** par `output_config.format` ; le schéma passe par `jsonSchemaOutputFormat` du SDK, qui
    retire `minimum`/`maximum` non pris en charge ;
  - renvoie le JSON conforme au schéma et journalise `ApiUsageLog` (phase, modèle, jetons) à chaque appel ;
  - **plus d'outil imposé** : Opus 5.5 et Sonnet 5.5 refusent `tool_choice` `tool`/`any` (400) ;
  - appel **en flux** (`stream().finalMessage()`) : le budget dépasse ~21 000 jetons, seuil au-delà duquel le SDK
    refuse un appel sans flux ;
  - lève une erreur si `stop_reason` n'est pas `end_turn` (refus de sécurité, réponse coupée).
- **Réflexion** : les trois modèles 5.5 réfléchissent (Opus toujours, Sonnet et Haiku par défaut), et la réflexion
  compte dans `max_tokens`.
  - `EFFORT` fixe l'effort par phase : ingestion `medium`, vérification `high`, Q&A `low`.
  - `runStructured` ajoute une marge de 32 000 jetons au budget de réponse de chaque appel. La recherche web du
    Q&A passe à 8 000 jetons, effort `low`.
- **Effort et anciens modèles** : `output_config.effort` fait échouer Haiku 4.5 et Sonnet 4.5 (400). Remettre un
  de ces modèles par `.env` casse l'appel ; garder des modèles qui acceptent l'effort.

### Données — [prisma/schema.prisma](prisma/schema.prisma)

- `Course` → `Section`, `StudyUnit` (→ `Fiche`, `Progress`), `Question` (→ `ReviewItem`), `OfficialKey`,
  `QaMessage`, `ApiUsageLog`.
- Conventions héritées de SQLite, toujours en vigueur sous MySQL :
  - pas de tableaux ni d'enums natifs. Les listes sont des **String JSON** (`@default("[]")`, ex. `sectionsLiees`,
    `notionsCles`, `options`, `historique`). Les « enums » sont des **String documentées** en commentaire
    (`statut`, `type`, `importance`, `statutValidation`). Toujours `JSON.parse`/`stringify` aux frontières ;
  - colonnes **en français** (`statut`, `enonce`, `bonneReponse`…). Ne pas calquer la convention `status`
    d'autres projets.
- `Course.actif` : un seul cours actif affiché en accueil.

### Stockage — [src/lib/paths.ts](src/lib/paths.ts)

- PDF sur disque local sous `storage/courses/<courseId>/`.
- PDF de test réels dans [docs/](docs/) (non versionnés). Cas de référence du cahier des charges : le cours
  **354 « L'oligothérapie »** (`F-354.pdf` + `F-exam-354.pdf`), 20 QCM A/B/C/D, passage 80/100, corrigé officiel
  reçu le lendemain de la remise.

### Config Next critique — [next.config.ts](next.config.ts)

- `serverExternalPackages` (`pdf-parse`, `@prisma/client`, `prisma`, `@prisma/adapter-mariadb`, `mariadb`) :
  **ne pas retirer**.
  - pdf-parse plante au regroupement (il lit un PDF de test quand `module.parent` est absent).
  - Prisma doit rester externe (recommandation officielle) ; l'adaptateur MySQL a des `require()` dynamiques.
- Le client Prisma est un singleton ([src/lib/prisma.ts](src/lib/prisma.ts)) pour survivre au rechargement à chaud.

## Déploiement

- **Production depuis juin 2026** : serveur OVH géré par RunCloud (`naturo@51.222.85.63`), domaine
  `naturo.le-caribou.ca`, base MariaDB via `@prisma/adapter-mariadb`.
- Build Next **standalone** dans `/home/naturo/webapps/app-naturo`, lancé par **PM2**
  (`~/pm2-local/node_modules/.bin/pm2`, process `naturofiche`, port 3001 derrière nginx-rc).
- Procédure complète : [tasks/DEPLOY.md](tasks/DEPLOY.md) (section OVH). Les anciennes cibles (tunnel Cloudflare,
  WHC cPanel) ne servent plus.
- **Accès** : `ACCESS_PASSWORD` est **rempli en production** depuis le 17/10/2026 (audit de sécurité). Vide = app
  ouverte, à réserver au local.
  - Le garde [src/proxy.ts](src/proxy.ts) couvre pages et `/api/*` (401 JSON pour l'API).
  - `/api/login` limite à 5 échecs par adresse (`X-Real-IP` posé par nginx) et 20 au total sur 15 min.
- **noindex** partout : en-tête `X-Robots-Tag` ([next.config.ts](next.config.ts)) + `metadata.robots`. Pas de
  `robots.txt` bloquant, sinon les robots ne liraient pas le noindex.
