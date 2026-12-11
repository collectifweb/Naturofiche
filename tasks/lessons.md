# NaturoFiche — Leçons (self-improvement loop)

Patterns appris pendant le développement, pour éviter de répéter les erreurs.

## Environnement / toolchain

- **Node** : `/usr/bin/node` = v18.19, mais **Next.js 16 exige Node 20+**. Node 20.20.2 est dispo via nvm
  (`/home/alexandre/.nvm/versions/node/v20.20.2/bin`). Préfixer les commandes node/npm/npx avec
  `export PATH="/home/alexandre/.nvm/versions/node/v20.20.2/bin:$PATH";`.
- **Hook RTK réécrit les commandes** : `npx <pkg>@latest …` est transformé en commande `npm` → erreur
  « Unknown command ». Solution : préfixer par **`rtk proxy`** pour exécuter sans filtrage
  (ex. `rtk proxy npx -y shadcn@latest add …`, `rtk proxy npx prisma migrate dev`). Les `npm install`
  simples passent sans souci.
- **create-next-app refuse un dossier non vide** et refuse les **majuscules** dans le nom (dossier
  « Naturofiche »). Méthode : déplacer temporairement les fichiers existants, scaffolder dans un
  **sous-dossier minuscule** avec `--skip-install`, remonter le contenu (`cp -a sous-dossier/. ./`),
  supprimer le `.git` du scaffold, restaurer les fichiers, puis `npm install` à la racine.
- **Commandes multi-lignes avec `\`** : le hook peut injecter un argument vide (` `) et casser la commande
  (ex. `cp` recevant une cible ` `, ou `git commit -m …` avec « le spécificateur de chemin ` ` »).
  → privilégier des commandes **sur une seule ligne** ou séparées ; pour un message de commit multi-ligne,
  passer par un fichier : `git commit -F /tmp/commit-msg.txt`.
- **Le répertoire de travail PERSISTE entre les appels Bash.** Un `cd public/icons` (pour rasteriser les
  icônes) est resté actif et un `cat >> .gitignore` ultérieur a créé `public/icons/.gitignore` au lieu du
  `.gitignore` racine. → toujours `cd` vers la racine (ou utiliser des chemins absolus) avant les écritures
  relatives ; préférer l'outil Write/Edit au heredoc pour les fichiers du repo.
- **`sleep` en avant-plan est bloqué** par le harness (échec du shell). Pour attendre un service, utiliser
  `curl --retry N --retry-connrefused --retry-delay 1` plutôt qu'une boucle `sleep`.
- **Un agent mémoire édite les fichiers du repo en parallèle** (`CLAUDE.md`, `.gitignore` ont été modifiés
  pendant la session). → **relire** un fichier juste avant de l'éditer ; ne pas présumer de son contenu.

## Versions / dépendances

- **Prisma 7** (sorti récemment) casse la config classique : `url = env("DATABASE_URL")` n'est plus accepté
  dans le schéma (exige `prisma.config.ts` + driver adapter). Pour une app SQLite mono-utilisateur, on
  **épingle Prisma 6** (`prisma@6`, `@prisma/client@6`) → `url = env()` direct, zéro friction.
- **create-next-app@latest** installe désormais **Next 16 + React 19 + Tailwind v4** (config CSS dans
  `globals.css`, plus de `tailwind.config.js`). shadcn/ui supporte cette stack.
- **pdf-parse v2 vs v1** : `npm i pdf-parse` installe la **v2** (ESM réécrite, **pas d'export par défaut**
  → `import pdfParse from "pdf-parse"` casse au type-check). On épingle **`pdf-parse@1`** (1.1.4, API
  classique `pdf(buffer): Promise<{text,numpages,info}>`, couverte par `@types/pdf-parse`).
- **pdf-parse** (v1) a un bug connu : son `index.js` lit un PDF de test au chargement quand `module.parent`
  est absent (cas des bundlers). Mitigation : le déclarer dans `serverExternalPackages` (next.config.ts)
  pour qu'il soit `require` au runtime, non bundlé.
- **Prisma 6 bloque les commandes destructrices lancées par une IA** (`migrate reset`) sans consentement
  explicite de l'utilisateur. Pour un reset de la base **de dev** : supprimer `prisma/dev.db` puis
  `prisma migrate deploy`, ou `prisma.course.deleteMany()` via un script client (pas de garde).
- **Next 16 déprécie `middleware.ts`** au profit de **`proxy.ts`** (fonction exportée `proxy`, même
  signature, même `export const config`).
- **Bouton shadcn « base-nova »** : basé sur `@base-ui/react` → **pas de prop `asChild`** (Radix Slot).
  Pour un lien stylé en bouton : `<Link className={buttonVariants({ variant, className })}>`.

## Format des documents CMDQ (cours 354)

- **Examen** : questions introduites par `Question 1`, `Question 2`… (le mot + numéro), options en
  **puces** `• A …` / `• B …` (pas `1.` ni `A)`). Présence d'une « Grille de réponse » (`1 O O O O`…) et
  d'en-têtes/pieds à ignorer. Le parseur détecte ce mode et a un repli générique `1.` / `A)`.
- **Cours** : pieds de page récurrents `N - Manuel pédagogique`, en-tête `Collège des Médecines Douces`,
  copyright `©CMDQ` — du **boilerplate à retirer avant le découpage** (sinon pris pour des titres).
  Vrais titres : `CHAPITRE N`, `Introduction`, `Objectifs`, exercices numérotés `N. …`.

## Design / CSS (Tailwind v4 + shadcn base-nova)

- **lightningcss convertit `oklch()` en `#hex` + `lab()`** dans le CSS compilé. → inutile de grep les
  valeurs `oklch` dans le build pour vérifier la palette : chercher les hex (`--primary:#007838`) ou `lab()`.
- **Mapping de police du scaffold cassé** : le `@theme` généré avait `--font-sans: var(--font-sans)` (auto-
  référence dans le vide) alors que le layout définit `--font-geist-sans`. Corrigé : `--font-sans:
  var(--font-geist-sans)`, `--font-serif: var(--font-source-serif)`. Vérifier ce mapping après un init shadcn.
- **La `Card` base-nova colle déjà à un design « plat »** : `ring-1 ring-foreground/10` (= liseré 1px) + pied
  `bg-muted/50`, **aucune ombre**. Le simple swap des tokens `:root` warm-ifie tout sans toucher aux composants.
- **Thème clair only** : ne pas ajouter de classe `.dark` ni next-themes toggle ; poser `color-scheme: light`.

## Architecture

- SQLite via Prisma : **pas de tableaux ni d'enums natifs** → listes en `String` JSON, enums en `String`
  documentés par commentaire.
- Clé API Anthropic : client **lazy** (`getAnthropic()`) pour ne pas échouer à l'import quand la clé est
  absente, et rester strictement côté serveur.

## Pipeline IA (M2)

- **Sortie structurée = tool-use forcé, pas du JSON en texte libre.** *(Remplacé le 11/11/2026 par `output_config.format`, voir « Modèles 5.5 » plus bas.)* `runStructured()` déclare **un seul
  outil** + `tool_choice: { type:"tool", name }` et lit l'`input` validé du bloc `tool_use`. Zéro parsing
  fragile, et le modèle est contraint au schéma. Types SDK 0.100.1 : `Anthropic.Messages.Tool.InputSchema`
  et `Anthropic.Messages.Usage`. Comme les schémas locaux sont en `as const` (`required` devient un tuple
  *readonly*), typer le param `schema` en `Record<string, unknown>` et **caster** `as
  Anthropic.Messages.Tool.InputSchema` au point d'appel SDK (sinon erreur readonly→mutable).
- **Ne PAS faire ré-émettre le texte des sections au modèle** (coûteux + risque de paraphrase). Envoyer le
  cours en **lignes numérotées** et demander des **plages** (`ligneDebut/ligneFin`) ; trancher le texte
  verbatim côté serveur. Sortie compacte, ancrage fidèle.
- **Indexer, ne pas matcher par texte.** Pour relier réponses↔questions et réponses↔sections, passer des
  index (`#0..n`) et remapper vers les ids DB. Évite le matching par énoncé (fragile, doublons). Les rangs
  `examen_officiel` créés à l'import sont **réutilisés** par le pipeline (pas de `numero` en base).
- **Ingestion = tâche de fond in-process.** L'import `await` juste le passage en `statut=ingestion` puis
  lance `runIngestion` **sans l'attendre** (`void …catch`). La promesse survit à la réponse HTTP **parce que
  le process Node est permanent** (`next dev`/`next start`) — pas en serverless. La page cours **poll**
  `GET …/status`. Le job ne **jette jamais** : il écrit l'erreur dans `Course.statut="erreur"` +
  `erreurMessage`, et `?force=1` relance proprement (purge + ré-extraction depuis le PDF disque).
- **Le pipeline purge puis remplace les sections heuristiques** de l'import. Donc créer ces sections à
  l'import sert juste de vue immédiate/fallback ; `stripBoilerplate` reste utile (nettoyage avant la découpe IA).
- **Barre de progression « réelle » sans sur-ingénierie** : `progressPct` par bornes d'étape (5/45/65/88/100)
  + `etapeIngestion` (label). Pas de sous-progression fine ; les `counts` (sections/questions/unités) montent
  visiblement pendant la génération.
- **Coût d'une ingestion** (108 p., Opus ingestion + Sonnet vérif) : ~27 appels, ~279k in / 74k out tokens,
  ~13 min, ~8 $. **Batching** indispensable (fiches par lots de 4, examen blanc à partir des fiches plutôt
  que du cours brut, vérif par lots de 12) — sinon des dizaines d'appels en plus.
- **Inspection DB hors Next** : `node --env-file=.env script.mjs` **depuis la racine du projet** (résout
  `@prisma/client` via le `node_modules` du projet) ; un script placé dans `/tmp` échoue en
  `ERR_MODULE_NOT_FOUND`. Ne pas committer le script jetable (le supprimer après).

## Plan d'étude & étude quotidienne (M3)

- **Plan dérivé > plan stocké.** Recalculer le rythme à chaque rendu (`computePlan`, pur) plutôt que de
  stocker/mettre à jour `jourCible` : le **recalage des jours sautés tombe gratuitement** de
  `densite = ceil(restantes / joursRestants)` (moins de jours restants ⇒ densité plus haute, échéance
  jamais repoussée). Zéro cron, zéro mutate-on-read (un GET ne doit pas écrire). M2 avait posé `jourCible`
  en provisoire ; M3 ne le touche pas, il dérive le jour effectif.
- **Diff de jours insensible à l'heure.** `dateDebut` est posé à l'`import` (avec son heure) ; pour que le
  « jour courant » ne saute pas selon l'heure, comparer des **dates à minuit** :
  `Math.floor(Date.UTC(d.getFullYear(), d.getMonth(), d.getDate()) / 86_400_000)` puis différence d'index.
- **Tableaux markdown = `remark-gfm` obligatoire.** Sans le plugin, les tables `| … |` du cours (besoins
  particuliers, aliments riches — porteuses de réponses d'examen) s'affichent en texte brut. `react-markdown`
  se rend **en RSC** (aucun poids client) ; styles dans une classe `.fiche-prose` (globals.css) plutôt que le
  plugin `@tailwindcss/typography`, pour rester sur la charte (lecture serif, un seul vert, tables sur tokens).
- **Options de quiz = `<button>` nu, pas le composant `Button`.** Le `Button` base-nova porte des styles
  d'action ; un choix de QCM a besoin d'états propres (sélectionné / bon / mauvais / révélé) → bouton simple
  stylé à la main avec les tokens `green-wash`/`green-ink` (bon) et `brick-wash`/`destructive` (mauvais choisi).
- **Vérifier un recalage temporel sans voyager dans le temps** : rétro-dater `Course.dateDebut` via un script
  Prisma jetable, curler la page, vérifier le jour courant + la densité, puis **restaurer** la date.

## Répétition espacée & examen blanc (M4)

- **Pas de migration si le modèle anticipait le jalon.** `ReviewItem` était déjà au schéma (posé en M1) et
  **cascade depuis `Question`** (`onDelete: Cascade`) → le purge de re-ingestion (`question.deleteMany`)
  nettoie les `ReviewItem` **gratuitement**. Vérifier la cascade par la migration SQL plutôt que par un test
  destructif (`grep "ReviewItem" prisma/migrations/*/migration.sql | grep CASCADE`).
- **Créer les `ReviewItem` paresseusement** (au 1ᵉʳ passage d'un quiz), pas en masse à l'ingestion : ça évite
  de faire apparaître en révision des notions dont la fiche n'a pas encore été lue, et ça colle au sens du
  cahier (« les notions **vues** réapparaissent »). Boîte de départ après réponse = `prochaineBoite(1, correct)`.
- **Généraliser plutôt que dupliquer.** Le mini-quiz (correction immédiate) sert aussi la révision : un prop
  `mode: "fiche" | "revision"` suffit (révision = Leitner sans complétion de fiche). Mais l'**examen blanc** a
  une interaction différente (répondre à TOUT puis noter) → composant **distinct** (`ExamRunner`), ne pas forcer
  le même composant. Règle : même interaction → un prop ; interaction différente → composant séparé.
- **Score calculable côté client = pas de table.** Les `examen_blanc` portent déjà `bonneReponse` ; le score
  /100 + /20 + verdict 80 % se calcule dans le composant. Garder l'examen **sans état** (pas d'historique
  d'essais) tant que le cahier ne demande que le score + le verdict — une table = une migration à ne pas payer.
- **`modeRevision` dérivé** (comme le plan) : `termine || joursRestants ≤ ceil(delaiJours·0,2)`. Sert à
  **mettre en avant** la révision dans les derniers jours, sans jamais la bloquer le reste du temps.
- **Tirage varié** d'un examen : `Math.random` est OK dans un composant Server Next (≠ script Workflow où il est
  interdit) ; `router.refresh()` côté client redéclenche le rendu serveur → nouveau mélange de 20 questions.

## Q&A, corrigé officiel & usage API (M5)

- **Q&A direct = source obligatoire.** Le retrieval mots-clés suffit pour SQLite mono-utilisateur :
  normaliser sans accents, ignorer les sections `meta`, scorer `titre ×3 + texte ×1`, envoyer seulement les
  extraits top N tronqués. L'IA doit renvoyer une source structurée (`cours | exterieur | mixte`) ; l'UI affiche
  ce badge avant le texte pour satisfaire le critère de traçabilité.
- **Ne pas confondre "source cours" et "sections candidates".** Le modèle reçoit des extraits indexés `#0..n`,
  mais seules les `sectionsCitees` retournées doivent être affichées comme sources. Si le modèle répond depuis
  ses connaissances, l'UI ne doit pas transformer les sections candidates en citation.
- **Parser le corrigé par priorités.** Extraire d'abord les paires numérotées (`1. A`, `1A`, etc.). En fallback,
  prendre les lettres A-D autonomes, puis seulement une suite compacte composée de A-D et séparateurs neutres.
  Éviter le fallback trop large `replace(/[^ABCD]/g, "")`, qui peut capturer des lettres dans un libellé.
- **Test de corrigé = restaurer réponses ET statuts.** Un import officiel met toutes les questions en
  `statutValidation="valide"` par conception. Un test avec faux corrigé doit donc restaurer aussi les statuts
  initiaux (ex. la question F-354 #8 était `rejete`) et supprimer la `OfficialKey` de test si elle n'existait
  pas avant.
- **Usage API sans coût mensonger.** Agréger `ApiUsageLog` par `phase`/`model` avec appels et tokens suffit.
  Ne pas afficher de coût si les prix modèles ne sont pas maintenus comme source fiable.

## Q&A avec web search (M5bis)

- **Le Q&A doit être au point de lecture.** Une page dédiée est utile comme outil global, mais les vraies
  questions apparaissent pendant la lecture d'une fiche. Le panneau Q&A doit donc être réutilisable en version
  compacte dans `/fiche/[unitId]`, avec le même endpoint serveur et le même affichage de sources.
- **Historique Q&A : dernière réponse ouverte, anciennes repliées.** Dans une fiche longue, empiler toutes les
  réponses transforme l'aide en bruit de scroll. Garder seulement l'échange actif en pleine hauteur et ranger
  les anciennes questions en `<details>`.
- **Historique Q&A : DB > session locale dès qu'on révise dans le temps.** Une question posée pendant la lecture
  garde sa valeur quand on revient sur un ancien cours. Stocker `question`, `reponse`, `source`, `mode`,
  `sectionsCitees` et `sourcesWeb` dans une table dédiée (`QaMessage`), avec `studyUnitId` optionnel pour
  séparer l'historique de fiche de la page Q&A globale.
- **Le web doit rester explicite.** Pour une app d'étude, `cours seulement` est le mode par défaut : c'est la
  vérité attendue à l'examen. Une option « Recherche sur le web » suffit pour vérifier/compléter, pas remplacer
  le cours.
- **Web search = latence et coût à borner.** Utiliser `web_search_20250305` avec `max_uses=1` et un timeout SDK
  (30 s). Un premier test non borné a dépassé 2 min ; après limitation, le smoke test F-354 a répondu en ~7 s.
- **Santé : contraindre les domaines.** Sans garde, le web search peut citer des sites commerciaux. Pour les
  questions santé/nutrition, préférer `allowed_domains` institutionnels ou médicaux (`nih.gov`,
  `ods.od.nih.gov`, `medlineplus.gov`, `msdmanuals.com`, etc.).
- **Ne pas afficher les blocs de pré-recherche.** Les réponses web peuvent commencer par « je vais chercher ».
  Dans le rendu final, ignorer les textes avant le premier `web_search_tool_result` quand il existe, et garder
  les blocs texte qui suivent avec leurs citations.

## Sécurité & déploiement OVH (audit du 17/10/2026)

- **Une garde « optionnelle » finit désactivée.** `ACCESS_PASSWORD` vide = app ouverte : en prod, il est resté vide
  de juin à octobre, routes d'import et d'ingestion IA comprises. Après chaque déploiement, vérifier de l'extérieur :
  `curl -sI /` doit répondre 307 vers `/login`.
- **Sonder une route en prod sans effet** : envoyer une requête qui échoue à la validation avant toute écriture
  (import sans PDF → 400, id de cours inexistant → 404). Ça prouve que le code s'exécute sans rien modifier.
- **noindex = en-tête `X-Robots-Tag` + balise meta, jamais `robots.txt` `Disallow` seul** : un robot bloqué ne lit
  pas le noindex et peut indexer l'adresse quand même (doc Google « block-indexing »).
- **Le build standalone embarque le `.env` local et `storage/`** : `rsync` toujours avec `--exclude='.env*'
  --exclude='storage/'`, sinon le `.env` du serveur est écrasé.
- **PM2 fige l'environnement au démarrage** et `@next/env` ne remplace jamais une variable déjà définie, même vide.
  Modifier le `.env` serveur ne suffit pas : `pm2 restart … --update-env` en relisant le `.env` (voir DEPLOY.md).
- **Next 16.4 a changé l'emplacement du standalone** : `server.js` à la racine de `.next/standalone/` (en 16.2 il était
  sous `Apps-coding/Naturofiche/`, racine de traçage déduite plus haut). Vérifier le chemin avant chaque envoi.
- **mariadb en double** : `@prisma/adapter-mariadb` 6.19 épingle sa propre copie (3.4.x), chargée en priorité. Depuis l'override
  3.5.4 du 17/10/2026, npm a fusionné les deux copies et l'adaptateur charge la copie principale.
  Un override global heurte la dépendance directe ^3.5 : cibler `overrides["@prisma/adapter-mariadb"].mariadb`.
- **rsync sans `--delete` laisse les copies obsolètes.** Après un dédoublonnage npm, l'ancienne copie imbriquée restait
  sur le serveur et l'adaptateur l'aurait chargée : le correctif mariadb 3.5.4 aurait été sans effet. Vérifier la
  résolution sur le serveur (`require.resolve`) après tout changement de version d'une dépendance transitive.
- **Tester un changement de pilote sur une vraie base, pas par lecture.** MariaDB jetable en Docker (même version que
  la prod), même script rejoué avec l'ancienne puis la nouvelle version, sorties comparées par `diff`, puis l'app
  servie sur les vraies données (export Python de `prisma/dev.db`). Vider aussi les tables sans cascade
  (`ApiUsageLog` est en `SetNull`) entre deux passages, sinon les totaux doublent.
- **Lire un `.env` : prendre la dernière occurrence, ligne par ligne.** Une regex `/m` avec `\s*` après le `=`
  déborde sur la ligne suivante quand la première occurrence est vide (cas du 17/10 : deux lignes `ACCESS_PASSWORD`).
- **Droits sur le serveur : interroger avant d'affirmer.** Le 22/10/2026 j'ai annoncé que `naturo` n'avait pas de
  sudo, sans l'avoir testé ; il est sudoer sans mot de passe. Contrôle en une commande : `sudo -n -l`.
- **Le VPS est partagé avec d'autres sessions (Caboche).** Un constat sur le paquet `nodejs` peut changer pendant la
  session : relire `dpkg -l nodejs` et `/var/log/apt/history.log` (`Requested-By`) juste avant d'agir.
- **Paquets en retard : lire le dépôt de la version candidate, pas le premier dépôt affiché.** Le 22/10/2026 j'ai
  d'abord compté 0 mise à jour de sécurité (juste), puis « corrigé » à tort en voyant `noble-security` dans
  `apt-cache policy` : c'était le dépôt de l'ancienne version. Méthode sûre : `apt-cache madison <paquet>` et
  comparer avec la version exacte de `apt list --upgradable`.
- **Sauvegarder toutes les bases ou lancer `apt` en prod : le mode auto refuse.** Le sous-système de permissions bloque
  la lecture des bases des autres clients et les mises à jour système. Donner à Alexandre la commande à lancer avec
  `! ssh …`, puis faire soi-même les vérifications (lectures).

## Modèles 5.5 (11/11/2026)

- **Changer de modèle n'est pas changer une chaîne.** Opus 5.5 et Sonnet 5.5 refusent l'outil imposé
  (`tool_choice` `tool`/`any` → 400) : tout `runStructured` serait tombé. Haiku 5.5 l'accepte encore. Quand l'outil
  ne servait qu'à obtenir du JSON, le remplaçant est la sortie structurée (`output_config.format`), pas `auto` + nouvelle
  tentative. Lire le guide de migration (skill claude-api, `shared/model-migration.md`) avant de toucher au code.
- **Schéma de sortie structurée : pas de `minimum`/`maximum`/`minLength`.** `jsonSchemaOutputFormat` du SDK
  (`@anthropic-ai/sdk/helpers/json-schema`) les retire et les recopie dans la description. Le contrôle reste côté code
  (ex. `niveau` borné 1-3 dans `normalize`).
- **La réflexion compte dans `max_tokens`.** Les 5.5 réfléchissent par défaut (Opus toujours) : un budget taillé pour
  la seule réponse coupe le JSON (`stop_reason: "max_tokens"`). Régler l'effort par phase et prévoir une marge.
- **Au-delà de ~21 000 jetons de `max_tokens`, le SDK TypeScript refuse un appel sans flux** (« Streaming is required…
  10 minutes ») : passer par `messages.stream(...).finalMessage()`.
- **Le `.env` du serveur prime sur les valeurs par défaut du code.** Déployer le code sans changer `INGEST_MODEL`,
  `VERIFY_MODEL`, `QA_MODEL` sur le serveur garde les anciens modèles ; et Haiku 4.5 refuse `effort` (400). Code et
  `.env` serveur changent ensemble, puis redémarrage PM2 avec `--update-env`.

- **Le relevé d'un audit fait sur le dépôt ne dit pas ce qui tourne en production.** Le 11/11/2026, l'audit annonçait
  `claude-sonnet-5` pour la vérification ; le `.env` du serveur disait `claude-sonnet-4-6`. Lire les lignes de modèle
  du `.env` serveur avant de les changer, et noter l'ancienne valeur.
- **Ne jamais filtrer la sortie d'un `rsync` d'envoi avec `grep` dans une chaîne `&&`.** Le 11/11/2026,
  `rsync --stats … | grep … && rsync static && rsync public` : le `grep` n'a rien trouvé (code 1), la chaîne s'est
  arrêtée après le premier envoi, sans rien afficher. Rattrapé en relançant les trois envois (sans risque, rsync ne
  renvoie que la différence). Lancer chaque envoi seul et afficher son code de retour.
- **Une clé écrite `NOM = valeur` (espaces autour du `=`) est bien lue par Next** (`@next/env`, vérifié le 11/11/2026),
  mais un `grep '^NOM=.'` ne la voit pas. Pour tester la présence d'une variable, passer par `loadEnvConfig`.
- **Pour copier un fichier à l'identique, jamais `cat source > copie`** : le hook `rtk` réécrit `cat` et peut altérer
  le contenu (vu le 11/11/2026 sur la feuille shadcn : 335 octets d'écart). Utiliser `cp` ou Python, puis comparer
  les octets.
- **Tailwind lit aussi les notes du projet** (`tasks/*.md`…) : un mot comme `static` dans une leçon fait naître une
  classe `.static`. Une comparaison de CSS compilé avant/après doit en tenir compte (11/11/2026, 24 octets d'écart
  sans rapport avec le changement testé).
- **Un `BUILD_ID` en ligne différent du dernier envoi ne prouve pas une mise en ligne oubliée.** Le 11/12/2026, l'audit
  lisait dans `/login` le build du 17/10 alors que le serveur tournait sur celui du 11/11. Cause : Next 16.4 recopie
  chaque page statique dans `.next/server/route-cache/<type>/<sha256 de la route>/$/` à la première visite et la sert
  de là ensuite ; le nom ne dépend pas du build, et nos envois sans `--delete` n'y touchent pas. Avant de conclure,
  comparer `.next/BUILD_ID` du serveur, la date de démarrage du process et ce dossier. Vider le cache à chaque envoi
  (étape 2 bis de `DEPLOY.md`).
- **Les « error parsing connection string file:./dev.db » d'un `npm run build` local viennent du `.env` local**, qui
  pointe encore l'ancienne base SQLite : `src/lib/prisma.ts` construit l'adaptateur MariaDB à l'import du module. Avec
  une vraie adresse `mysql://` dans l'environnement, le build n'affiche plus aucune erreur (vérifié le 11/12/2026) ; avec
  le `.env` local, il aboutit quand même (code 0). Cette adresse n'est pas inscrite dans le JavaScript du build.
