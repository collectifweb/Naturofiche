# NaturoFiche — Suivi des tâches

App mono-utilisateur, locale, PWA mobile-first. Ingère un cours CMDQ + son examen
(PDF texte), génère un parcours d'étude court (fiches, quiz, examen blanc) avec
répétition espacée. IA Anthropic côté serveur uniquement.

Cadence : **jalon par jalon**, plan validé avant chaque implémentation.

---

## M1 — Socle technique ✅ livré et validé

Boucle livrée : **import → extraction texte → découpage structurel provisoire → affichage des sections.**

- [x] Scaffold Next.js 16 (App Router, TS, Tailwind v4, `src/`) — Node 20 requis
- [x] shadcn/ui (style base-nova) + composants : button, card, input, label, badge, progress, sonner, separator, chip
- [x] Prisma 6 + SQLite : schéma **complet** (Course, Section, StudyUnit, Fiche, Question, Progress, ReviewItem, OfficialKey, ApiUsageLog) + migration `init` + singleton `src/lib/prisma.ts`
- [x] Libs serveur : `pdf.ts` (extraction), `sectioning.ts` (découpe heuristique), `exam-parse.ts` (QCM), `anthropic.ts` (client lazy + config modèles, non appelé en M1)
- [x] Page `/import` (mobile-first) + API `POST /api/import` (upload → storage local → extraction → sections + questions)
- [x] Page `/course/[id]` (sections + types + nb questions) ; home `/` mono-cours
- [x] PWA : `manifest.webmanifest`, icônes (feuille verte) 192/512/maskable + apple-touch, `sw.js` (network-first), enregistrement en prod
- [x] Garde d'accès optionnelle : `src/proxy.ts` (Next 16) + `/login` + `/api/login` (actif si `ACCESS_PASSWORD`)
- [x] Docs : ce fichier, `lessons.md`, `README.md`, `CLAUDE.md` rempli, `.env.example`, `.gitignore`
- [x] `npm run build` vert (Next 16 / Turbopack)
- [x] Test bout-en-bout sur `docs/F-354.pdf` + `docs/F-exam-354.pdf` (44 sections, **20** questions)
- [x] git init + commit initial (`6bc3c60`)

### Notes M1
- Découpage **volontairement grossier** : l'objectif M1 est « afficher des sections », pas la qualité finale (c'est M2).
- En M1, le statut d'un cours passe directement à `pret` après extraction (pas encore d'ingestion IA).
- Les questions d'examen sont stockées en `type=examen_officiel`, `bonneReponse` null (déduite en M2 / importée en M5).

### Review M1

Testé de bout en bout sur le cours **354 « L'oligothérapie »** (108 p.) + son examen (10 p.) :

- **Examen → 20/20 questions** extraites, chacune avec 4 options A/B/C/D propres. Le format réel CMDQ
  diffère de l'hypothèse initiale (`Question 1` + options `• A …`, pas `1.` / `A)`), avec une grille de
  réponse et du boilerplate à ignorer — parseur corrigé en conséquence.
- **Cours → 44 sections** (notion 38, tableau 5, diathèse 1). Le découpage initial donnait 92 sections
  polluées par les pieds de page « N - Manuel pédagogique » pris pour des titres → ajout d'un
  `stripBoilerplate()` (motifs CMDQ + règle générique sur lignes courtes récurrentes) qui nettoie
  aussi le texte pour M2. Les gros chapitres ne sont pas encore sous-découpés (attendu : c'est le rôle
  de l'IA en M2).
- **Routes HTTP** : `/`, `/course/[id]`, `/import`, `/manifest.webmanifest`, `/sw.js`, icônes → 200.
- **Garde d'accès** prouvée : sans cookie → 307 vers `/login` ; mauvais mot de passe → 401 ; bon mot de
  passe → cookie `nf_auth` → 200.

**Limites assumées M1** : découpage volontairement grossier (sous-sections d'oligoéléments non isolées,
« Introduction » court parfois classé `tableau`), pas d'ingestion IA ni de hiérarchisation
essentiel/utile/secondaire — tout cela est le cœur de **M2**.

**Prérequis machine** : Node 20+ (Next 16). Le serveur permanent doit tourner sous Node 20.

---

## Post-M1 (avant M2) ✅

- [x] **PDF d'examen optionnel** à l'import : si aucun fichier d'examen, on cherche les QCM dans le PDF
  du cours (repli) ; `cheminPdfExamen` rendu nullable (migration `exam_optional`). Testé : cours seul → 200,
  cours + examen → 20 questions (pas de régression).
- [x] **Fix hydratation** : `suppressHydrationWarning` sur `<html>` (attributs injectés par extensions navigateur).
- [x] **Passe design** : design system [DESIGN.md](../DESIGN.md) / [PRODUCT.md](../PRODUCT.md) appliqué — tokens
  `oklch` papier chaud + vert herbacé dans `globals.css`, polices Geist / Source Serif 4, composant `Chip`
  (essentiel/utile/secondaire), thème **clair only**, restyle des 3 écrans. `tsc` + `build` verts.
- [x] **Doc-sync** : README / CLAUDE / tasks réconciliés avec le code avant compaction.

---

## M2 — Pipeline d'ingestion IA + agent de vérification ✅ livré et validé

Pipeline [src/lib/ingest/](../src/lib/ingest/) en **4 étapes**, tâche de fond in-process, sortie structurée par tool-use.

- [x] **Migration** `m2_ingestion_progress` : `Course.etapeIngestion`, `progressPct`, `erreurMessage`
- [x] **`runStructured`** ([src/lib/anthropic.ts](../src/lib/anthropic.ts)) : tool-use forcé + journalisation `ApiUsageLog`
- [x] **Étape 1 — `structure.ts`** (Opus) : découpe adaptative + hiérarchisation essentiel/utile/secondaire (lignes numérotées → plages de lignes)
- [x] **Étape 2 — `answers.ts`** (Opus) : déduction des réponses + justification ancrée + section source (indexation → ids DB)
- [x] **Étape 3 — `generate.ts`** (Opus) : unités d'étude réparties sur le délai, fiches + mini-quiz, réservoir examen blanc
- [x] **Étape 4 — `verify.ts`** (Sonnet, modèle distinct) : verdict valide/corrige/rejete, sans bloquer le cours
- [x] **Endpoints** : `POST /api/course/[id]/ingest` (fire-and-forget, `?force=1`), `GET …/status` (polling) ; import → `statut=ingestion` + trigger
- [x] **UI** : [IngestionProgress](../src/components/ingestion-progress.tsx) (barre + polling + relance) ; page cours = progression OU contenu hiérarchisé (Chip importance, réponses + justif + source, fiches)
- [x] **Idempotent / re-runnable** : purge des artefacts M2 + ré-extraction depuis le PDF disque
- [x] `npm run build` vert + `eslint` clean

### Review M2 (run live F-354, ~13 min, Opus + Sonnet)
- **57 sections** : 29 essentiel · 18 utile · 2 secondaire · 8 méta (exclus). Diathèses (7) et tableaux (7) bien isolés.
- **20/20 questions d'examen** déduites, **20/20 ancrées** à une section (critère §12) ; **19 validées + 1 rejetée** par le vérificateur (flaggée « à vérifier », comportement attendu). Réponses équilibrées A6/B4/C5/D5.
- **47 fiches** (1 par unité essentiel/utile) + 94 quiz de vérif + 22 examen blanc. Validation globale : 131 valides / 5 rejetés.
- **Coût** : 27 appels (15 Opus ingestion + 12 Sonnet vérif), ~279k in / 74k out tokens (~8 $) — one-time, maîtrisé.

**Limites assumées M2** : la vérification se concentre sur les questions (chemin critère §12) ; l'audit d'hallucination des fiches est léger (le quiz d'une fiche sert de garde indirecte). Régénération = la correction proposée par le vérificateur (pas de 2ᵉ passe Opus). La distribution `jourCible` est provisoire (répartition uniforme essentiel d'abord) — le **rythme non bloquant + recalage = M3**.

## M2bis (idées si besoin)
- 2ᵉ passe de régénération Opus pour les questions `rejete` persistantes.
- Audit d'hallucination dédié des fiches (section source vs contenu).

## M3 — Plan d'étude + étude quotidienne ✅ livré et validé

Rythme **dérivé** (recalculé à chaque rendu, jamais stocké) + lecture de fiche + mini-quiz interactif. **Aucune migration** (tout le modèle existait déjà).

- [x] **Moteur de plan** [src/lib/plan.ts](../src/lib/plan.ts) (`computePlan`, pur) : jour courant, densité recompactée (`ceil(restantes/joursRestants)`), affectation des unités incomplètes aux jours, échéance, rythme (à jour/avance/retard/terminé). Recalage des jours sautés **automatique et sans écriture**.
- [x] **Rendu markdown** : `react-markdown` + `remark-gfm` (tableaux), [FicheMarkdown](../src/components/fiche-markdown.tsx) (RSC) + classe `.fiche-prose` ([globals.css](../src/app/globals.css), lecture serif).
- [x] **Mini-quiz interactif** [QuizRunner](../src/components/quiz-runner.tsx) (client) : sélection → correction immédiate + justification (renvoi à la fiche) → enregistrement complétion + score.
- [x] **Endpoint** `POST /api/course/[id]/progress` ([route](../src/app/api/course/%5Bid%5D/progress/route.ts)) : upsert `Progress` (`completeLe`+`scoreQuiz`) + renvoie la fiche incomplète suivante.
- [x] **Page fiche** [/course/[id]/fiche/[unitId]](../src/app/course/%5Bid%5D/fiche/%5BunitId%5D/page.tsx) : fil d'Ariane, fiche markdown, notions-clés, mini-quiz, navigation préc./suiv.
- [x] **Tableau de bord** [/course/[id]](../src/app/course/%5Bid%5D/page.tsx) : en-tête plan + « Continuer l'étude » + fiches groupées par jour effectif + référence (sections/examen) repliée. Home enrichie (statut plan + deep-link « Continuer »).
- [x] `npm run build` vert + `eslint` clean + `tsc` OK.

### Review M3 (vérif sur F-354 déjà ingéré, 47 unités, délai 30)
- **Tableau de bord** : « Jour 1 / 30 », lot du jour (≈ 2 fiches : 47/30), échéance, rythme « à jour », bouton « Continuer ».
- **Page fiche** : markdown rendu **avec tableaux GFM** (besoins particuliers, aliments riches — cahier §10 : 1 `<table>`, 3 `<th>`, 26 `<td>`), mini-quiz interactif, nav préc./suiv.
- **Complétion** : `POST …/progress` → `Progress.completeLe`+`scoreQuiz=100` écrits, `prochaineFicheId` renvoyé pour enchaîner. (Reset après test → état post-ingestion vierge.)
- **Recalage §12 prouvé** : rétro-datage `dateDebut` de 10 j → « Jour 11 / 30 », densité **1 → 3 fiches/jour** (`ceil(47/20)`), échéance = start+29 **non repoussée** (plafond 30 j respecté). `dateDebut` restauré.

**Limites assumées M3** : l'examen blanc (réservoir déjà généré en M2) n'est pas encore **passable/noté** — c'est M4. Le délai est fixé à l'import (édition post-import = amélioration optionnelle). Pas de bascule « mode révision » de fin de parcours (Leitner = M4).

## M4 — Répétition espacée + examen blanc ✅ livré et validé

Boîtes de Leitner sur les `quiz_verif` + examen blanc noté. **Aucune migration** (`ReviewItem` existait déjà, cascade depuis `Question`).

- [x] **Moteur Leitner** [src/lib/leitner.ts](../src/lib/leitner.ts) (pur) : 5 boîtes, intervalles `[1,2,4,7,12]` j, `prochaineBoite` (+1 si juste / retour 1 si faux), `dateEcheance`, `estEchu`, `prioriserRevision` (boîtes basses puis plus anciennes).
- [x] **Endpoint** `POST /api/course/[id]/review` ([route](../src/app/api/course/%5Bid%5D/review/route.ts)) : upsert `ReviewItem` (boîte, échéance, historique) par notion ; renvoie le nb d'échus.
- [x] **QuizRunner généralisé** ([quiz-runner](../src/components/quiz-runner.tsx)) : prop `mode` `fiche | revision` — alimente Leitner dans les deux modes ; mode fiche garde la complétion (progress).
- [x] **Page révision** [/course/[id]/revision](../src/app/course/%5Bid%5D/revision/page.tsx) : sert les notions échues (sinon les prioritaires) en lot de 10, mode `revision`.
- [x] **Examen blanc noté** [ExamRunner](../src/components/exam-runner.tsx) + page [/course/[id]/examen](../src/app/course/%5Bid%5D/examen/page.tsx) : 20 QCM mélangés, répondre à tout → **score /100 + /20 + réussite/échec (seuil 80 %)** + correction renvoyant à la section.
- [x] **Mode révision** : `plan.modeRevision` (derniers ~20 % du délai ou terminé) → CTA « Réviser » (badge échus) + « Examen blanc » sur le dashboard, mis en avant ; lien examen sur la home.
- [x] `npm run build` vert + `eslint` + `tsc`.

### Review M4 (vérif sur F-354 ingéré)
- **Leitner** : `POST …/review` (1 juste / 1 faux) → `ReviewItem` créés (boîte 2 / boîte 1), échéance = +2 j / +1 j, `historique` rempli. Re-tests OK.
- **Mode révision** : `dateDebut` rétro-daté à J-24 → « Jour 25 / 30 » + encart « Dernière ligne droite », révision en CTA primaire. `/revision` sert les notions priorisées. Date restaurée.
- **Examen blanc** : `/examen` → 20 QCM ; score `bons/total` → /100 + /20, verdict ≥ 80 % ; correction + renvoi section.
- **Cascade** : migration confirme `ReviewItem … ON DELETE CASCADE` → le purge de re-ingestion (`question.deleteMany`) nettoie les `ReviewItem`. ReviewItem de test supprimés (état vierge).

**Limites assumées M4** : l'examen blanc est **sans état** (score calculé + affiché, pas d'historique d'essais persisté — évite une migration ; §12 ne demande que le score + verdict). Les `examen_blanc` restent hors Leitner (jeu distinct des `quiz_verif`). La révision porte sur les notions **déjà vues** (les non-vues passent par les fiches).

## M5 — Q&A + corrigé officiel + suivi API ✅ livré

> Spec d'implémentation **autonome** : [tasks/M5-plan.md](M5-plan.md) (à dérouler dans une session fraîche).

Contraintes M5 à garder visibles :
- [x] **Aucune migration** (`OfficialKey` + `ApiUsageLog` existent ; Q&A sans état).
- [x] Commandes Node avec `export PATH="/home/alexandre/.nvm/versions/node/v20.20.2/bin:$PATH";`.
- [x] IA strictement serveur : Q&A via route API + `runStructured`, jamais côté client.
- [x] Routes Next 16 : `params: Promise<{ id: string }>` + `dynamic = "force-dynamic"` ; liens boutons via `buttonVariants`, sans `asChild`.

Plan d'implémentation à valider avant de coder :
- [x] **Q&A lib** : créer `src/lib/qa.ts` avec retrieval mots-clés pur (`Section`, top 4, exclusion `meta`) + appel `runStructured` phase `qa`, modèle `MODELS.qa`, schéma `{ reponse, source, sectionsCitees }`.
- [x] **Q&A API/UI** : ajouter `POST /api/course/[id]/qa`, garde cours `pret`, remap des sections citées ; créer `QaPanel` client avec historique local, badge source (`cours` / `complément extérieur` / `cours + extérieur`) et page `/course/[id]/qa`.
- [x] **Corrigé lib** : créer `src/lib/corrige.ts` avec `parseCorrige` robuste (paires numérotées, suite de 20 lettres, lettres séparées) + `calculerEcarts` selon les `examen_officiel` ordonnées par `id`.
- [x] **Corrigé API/UI** : ajouter `POST /api/course/[id]/corrige` (upsert `OfficialKey`, journalisation JSON des écarts, correction des `bonneReponse`, `statutValidation="valide"`), composant `CorrigeImport` avec aperçu local, toast et page `/course/[id]/corrige`.
- [x] **Usage API** : ajouter page `/course/[id]/usage` qui agrège `ApiUsageLog` par `phase`/`model` avec appels, tokens in/out et total.
- [x] **Câblage dashboard** : ajouter une section « Outils » sur `/course/[id]` avec liens Q&A, Corrigé officiel et Usage API, en respectant le design mobile-first.
- [x] **Vérifications automatisées** : lancer `npm run lint`, `npx tsc --noEmit`, `npm run build` sous Node 20.
- [x] **Vérif live F-354** (`cmq0xcvix0000osbydme0whft`, `http://localhost:3000`) : tester Q&A zinc, import corrigé avec 2 écarts puis restaurer l'état, vérifier page usage et ligne `qa`.
- [x] **Docs de fin** : cocher M5 + Review dans ce fichier, ajouter les leçons M5, mettre à jour `CLAUDE.md` et `README.md` en marquant NaturoFiche complet M1→M5.
- [x] **Git** : commit conventionnel sans attribution IA ; ne pas pousser sans demande explicite.

### Review M5 (vérif sur F-354 ingéré)
- **Q&A** : `/course/cmq0xcvix0000osbydme0whft/qa` répond 200 ; `POST /api/course/cmq0xcvix0000osbydme0whft/qa` avec « Quels sont les signes de carence en zinc ? » → réponse sur les signes de carence, `source="cours"`, section citée « Zinc (Zn) ». L'appel a journalisé 1 ligne `qa` (`claude-haiku-4-5-20251001`, 2 778 in / 252 out).
- **Corrigé officiel** : `POST /api/course/cmq0xcvix0000osbydme0whft/corrige` avec 20 réponses dont 2 modifiées → `total=20`, `ecarts=2`, `OfficialKey` créée avec 20 réponses + 2 écarts, réponses 1/2 corrigées. État restauré ensuite : `OfficialKey=null`, réponses 1/2 revenues à D/A, question #8 revenue à `statutValidation="rejete"`.
- **Usage API** : `/course/cmq0xcvix0000osbydme0whft/usage` répond 200 et agrège les logs : ingestion 15 appels / 194 146 in / 60 393 out ; Q&A 1 appel / 2 778 in / 252 out ; vérification 12 appels / 84 915 in / 13 438 out ; total 28 appels / 281 839 in / 74 083 out.
- **Validation technique** : `npm run lint`, `npx tsc --noEmit`, `npm run build` verts sous Node 20. Le build a nécessité l'accès réseau pour `next/font` (polices Google), puis a compilé toutes les routes M5.

**Limites assumées M5 initial** : Q&A sans historique persistant et sans embeddings (retrieval lexical), pas de web live (repli sur connaissances du modèle), pas d'estimation de coût affichée pour éviter des prix obsolètes. La limite d'historique a été levée ensuite par le jalon post-M5 ci-dessous.

## M5bis — Q&A avec recherche web ✅ livré

Objectif : enrichir le Q&A sans contaminer le mode d'étude par défaut.

- [x] **Recherche web explicite** : garder la recherche web désactivée par défaut ; ajouter une option « Recherche sur le web » dans l'UI Q&A.
- [x] **Serveur uniquement** : ajouter un appel Anthropic avec outil serveur `web_search_20250305`, `max_uses` limité, journalisé en phase `qa`.
- [x] **Sources visibles** : afficher les sections du cours citées + les sources web retournées (titre/URL si disponibles).
- [x] **Usage** : la page `/usage` doit refléter l'appel `qa` web via `ApiUsageLog`.
- [x] **Validation** : lint, `tsc --noEmit`, build, smoke test live F-354.
- [x] **Docs + git** : mettre à jour README/CLAUDE/lessons/todo, commit local sans push automatique.
- [x] **Q&A dans les fiches** : rendre `QaPanel` réutilisable en mode compact et l'afficher directement sur `/course/[id]/fiche/[unitId]`, avant le mini-quiz.
- [x] **Historique compact** : dans les fiches, garder la dernière réponse ouverte et replier les anciennes dans « Questions précédentes ».

### Review M5bis (vérif sur F-354)
- **Mode explicite** : `/course/cmq0xcvix0000osbydme0whft/qa` garde la recherche web désactivée par défaut et propose une option « Recherche sur le web ».
- **Web search** : `POST /api/course/cmq0xcvix0000osbydme0whft/qa` avec `mode="cours_web"` et « Le zinc est-il encore recommandé aujourd'hui pour soutenir l'immunité ? » → réponse `source="mixte"`, sections cours citées (Application symptomatique, Zinc, Cuivre-Zinc) + sources web NIH/PMC/MSD. Latence observée après limitation : ~7 s.
- **Garde coût/latence** : outil serveur `web_search_20250305`, `max_uses=1`, timeout SDK 30 s, domaines autorisés santé/institutionnels (`nih.gov`, `ods.od.nih.gov`, `medlineplus.gov`, `msdmanuals.com`, etc.).
- **Usage API** : Q&A total sur F-354 = 3 appels / 31 789 in / 1 258 out ; total cours = 30 appels / 310 850 in / 75 089 out.
- **Validation technique** : `npm run lint`, `npx tsc --noEmit`, `npm run build` verts sous Node 20.

**Limites assumées M5bis initial** : pas de persistance d'historique web, pas de coût web dédié en DB (le schéma ne stocke que tokens/appels par phase), et sources web contraintes à des domaines fiables plutôt qu'à tout le web. La persistance d'historique a été ajoutée ensuite.

### Review post-M5bis — Q&A contextuel dans les fiches
- **Usage réel** : le module Q&A est disponible directement pendant la lecture d'une fiche révisable, parce que les questions apparaissent à ce moment-là.
- **Implémentation** : [QaPanel](../src/components/qa-panel.tsx) accepte maintenant un mode `compact` + textes configurables ; la page fiche l'insère entre les notions-clés et le mini-quiz ; la dernière réponse reste ouverte et les anciennes sont repliables.
- **Validation technique** : `npm run lint` et `npx tsc --noEmit` verts sous Node 20.

## Post-M5 — Historique Q&A persistant ✅ livré

Objectif : conserver les questions/réponses quand on revient sur une fiche ou un ancien cours.

- [x] **Migration DB** : ajouter `QaMessage` (`courseId`, `studyUnitId` optionnel, question, réponse, source, mode, sections citées JSON, sources web JSON, date).
- [x] **API Q&A** : `GET /api/course/[id]/qa` recharge les 50 derniers messages du scope courant ; `POST` sauvegarde l'échange après la réponse IA.
- [x] **Fiches** : passer `studyUnitId` au `QaPanel`, pour un historique séparé par fiche.
- [x] **UI compacte** : garder la dernière réponse ouverte et les anciennes dans « Questions précédentes ».
- [x] **Docs + validation partielle** : mettre à jour README/CLAUDE/lessons/todo ; relancer lint, `tsc` et smoke DB. Build/live à relancer hors sandbox.

### Review post-M5 — Historique Q&A
- **Persistance** : les questions posées depuis une fiche sont rattachées à son `StudyUnit` et rechargées au retour sur cette fiche.
- **Scope** : la page Q&A globale garde son historique de cours (`studyUnitId=null`) séparé de l'historique des fiches.
- **Migration** : `20260605155011_qa_history` crée `QaMessage`, cascade sur suppression du cours et `SET NULL` si une fiche est supprimée.
- **Validation** : `npm run lint` et `npx tsc --noEmit` verts ; smoke DB sur F-354/fiche `cmq0xe6ya003josbysiv9mr2w` OK (création, lecture, suppression d'une entrée test).
- **À relancer hors sandbox** : `npm run build` échoue ici uniquement sur `next/font` sans accès Google Fonts ; le serveur dev ne peut pas être démarré depuis le sandbox (`listen EPERM`).

## Correctifs audit sécurité du 17/10/2026 — noindex, garde d'accès, dépendances ✅ déployé le 17/10

### Constats (17/10, avant correctif)
- **Vérifié en prod** : `/` répond 200 sans redirection ; `/robots.txt` 404 ; aucun `X-Robots-Tag` dans les en-têtes.
- **Vérifié en prod** (requêtes invalides exprès : aucune écriture, aucun appel IA) : `POST /api/import` sans PDF → 400
  « Le PDF du cours est requis. » ; `POST /api/course/<faux id>/ingest` → 404 ; `POST …/qa` → 404 ;
  `POST /api/login {}` → `{"ok":true}` ⇒ `ACCESS_PASSWORD` est vide en prod et les routes s'exécutent sans authentification.
- **Lu** : `src/proxy.ts` couvre déjà pages **et** `/api/*` dès que `ACCESS_PASSWORD` est rempli ; la variable est lue
  à l'exécution (vérifié dans le build local actuel), pas figée au build.
- **Lu** : pire cas ouvert = `POST /api/course/<id>/ingest` sur le cours prêt (id visible dans les liens de l'accueil) :
  le cours repasse en ingestion ; si les PDF sont sur le serveur, fiches/progression/quiz sont purgés puis régénérés par
  Opus (~8 $ d'après lessons.md), sinon le cours passe en `erreur`.

### 1. noindex
- [x] `next.config.ts` : `headers()` → `X-Robots-Tag: noindex, nofollow` sur toutes les routes (pages, API, statiques).
- [x] `src/app/layout.tsx` : `metadata.robots = { index: false, follow: false }` → `<meta name="robots">` en filet.
- [x] **Pas** de `robots.txt` `Disallow: /` : un robot bloqué ne voit jamais le noindex (doc Google « block-indexing », lue).

### 2. Protection
- [x] Activer le garde existant : `ACCESS_PASSWORD` rempli sur le serveur (cookie 60 jours, déjà codé).
- [x] `src/proxy.ts` : `/api/*` sans cookie → 401 JSON au lieu d'une redirection vers `/login`.
- [x] Limite de tentatives sur `/api/login` (choix d'Alexandre), en mémoire, façon Master Tasklist : 5 échecs / 15 min par
  adresse, 20 au total, 429 au-delà. Mot de passe choisi par Alexandre.

### 3. Dépendances (commit séparé, facile à annuler)
- [x] `next` + `eslint-config-next` 16.2.7 → 16.4.2 (tire `sharp` ^0.35.5).
- [x] `mariadb` : override ciblé `@prisma/adapter-mariadb › mariadb` 3.4.5 → 3.4.7 (la copie que Prisma charge) +
  dépendance directe ^3.5.2 → ^3.5.4 (copie embarquée, non chargée). Un override global à 3.4.7 heurterait la dépendance directe.

### 4. Tests (local ; le garde répond avant toute requête en base)
- [x] `npm run lint` + `npm run build` verts ; `process.env.ACCESS_PASSWORD` toujours lu à l'exécution dans le nouveau build.
- [x] `next start` avec mot de passe de test : en-tête sur `/login`, `/`, `/api/import`, un `/_next/static/…`, le manifest ;
  meta robots dans `/login` ; `/` → 307 `/login` ; `POST /api/import` → 401 ; mauvais mot de passe → 401 ; bon → cookie ;
  avec cookie → garde franchi.
- [x] Résultat (Next 16.2.7 puis 16.4.2) : tout conforme ; 6ᵉ échec depuis une adresse → 429, bon mot de passe
  depuis une autre → 200 ; 20 échecs au total → 429 pour tous. `server.js` est passé à la racine de `.next/standalone/`.
- [x] Reste signalé, hors périmètre : mariadb 3.4.7 garde l'avis modéré GHSA-cx2f-j9fh-8g68 (aucun correctif en 3.4.x). → Réglé le même soir : passage en 3.5.4 (voir « Suite »).

### 5. Docs
- [x] `CLAUDE.md` (section Déploiement : OVH/RunCloud, plus le tunnel Cloudflare), `tasks/DEPLOY.md` (WHC → OVH),
  README (`ACCESS_PASSWORD`), `lessons.md`.

### 6. Commit + push (chemins explicites)
- [x] 3 commits : noindex + garde, dépendances, docs.

### 7. Déploiement OVH (`naturo@51.222.85.63`, `/home/naturo/webapps/app-naturo`)
- [x] Procédure absente du dépôt : SSH autorisé par Alexandre le 17/10 → lire le serveur, puis documenter.
- [x] Mettre `ACCESS_PASSWORD` dans l'environnement du serveur, déployer le build, redémarrer.

### 8. Vérification publique
- [x] `X-Robots-Tag` présent ; `/` → `/login` ; `POST /api/import` → 401 ; connexion → accueil + une fiche rendue.

### Bilan (déployé le 17/10/2026 vers 22 h 40, heure de Montréal)
- **Vérifié en public après déploiement** : `/` → 307 `/login` ; `x-robots-tag: noindex, nofollow` sur `/`, `/login`,
  `/robots.txt`, le manifest et l'API ; meta robots dans `/login` ; `POST /api/import`, `…/ingest`, `…/qa` → 401 ;
  connexion vide → 401 ; sonde Server Action (`Next-Action`) → 307.
- **Vérifié connecté** : accueil, cours, fiche (texte + quiz), examen, révision, Q&A, usage → 200 ; polices, CSS,
  icônes, `sw.js` → 200 ; Next servi = 16.4.2 ; journal d'erreurs PM2 vide depuis le redémarrage.
- **Serveur** : sauvegarde `~/sauvegardes/app-naturo-20261018-0241.tgz` (heure du serveur, UTC) ; `.env` serveur
  modifié sur la seule ligne `ACCESS_PASSWORD` (mot de passe choisi par Alexandre, jamais affiché) ; `pm2 save` fait.
- **Constat** : 332 erreurs « Server Action introuvable » du 6/06 au 16/10 dans le journal, alors que l'app n'en a
  aucune (probablement des robots qui sondent des failles de Next : déduction). Désormais arrêtées par le garde.
- **Reste, hors périmètre** (les 4 points ont été réglés le même soir, voir « Suite ») : avis modéré GHSA-cx2f-j9fh-8g68 sur mariadb 3.4.7 (correctif seulement avec
  `@prisma/adapter-mariadb` 7, saut majeur) ; dossier mort `node_modules.npm-failed-20260605202030` sur le serveur
  (laissé en place) ; mentions « SQLite » encore présentes dans CLAUDE.md/README alors que la prod est en MariaDB.

### Suite le 17/10 — les 4 points restés en suspens ✅
- [x] **mariadb (GHSA-cx2f-j9fh-8g68)** : override ciblé 3.4.7 → 3.5.4, **sans** Prisma 7. Vérifié : l'adaptateur 6.19.3
  n'appelle que `createPool`, `getConnection`, `query`, `end` ; journal mariadb 3.5 sans retrait d'API. Essai sur MariaDB
  11.4 en Docker : sorties identiques à 3.4.7 (types, textes longs, dates, JSON, groupBy, transactions, cascades) ; app
  servie sur les données F-354 : 8 pages en 200, progression et révision écrites. `npm audit` : plus de faille sur next,
  sharp, mariadb ni l'adaptateur. En prod, ancienne copie imbriquée supprimée, résolution vérifiée sur 3.5.4.
- [x] **Dossier mort** `node_modules.npm-failed-20260605202030` : archivé (`~/sauvegardes/…tgz`, 1 546 entrées, 59 Mo)
  puis supprimé.
- [x] **Doc SQLite** : CLAUDE.md, README, `.env.example`, commentaire du schéma → MariaDB/MySQL, `prisma db push`.
- [x] **Citations des fiches** : liseré vert 2px → liseré chaud 1px (DESIGN.md). Captures avant/après en prod, bureau et
  mobile : 2px vert → 1px `--border`.
- **Vérifié en prod après déploiement** : `/` → 307, API → 401, noindex présent ; connecté : 8 pages en 200 ; journal
  d'erreurs vide depuis le redémarrage. Sauvegarde avant déploiement : `~/sauvegardes/app-naturo-20261018-0258.tgz`.

## Node 24.22.1 et mise à jour du VPS — 21/10/2026 (soir, heure de Montréal ; 22/10 UTC)

- [x] **Node 24.22.1** (faille du 21/10) : paquet installé depuis le compte `caboche` à 02:49 UTC ; naturofiche relancé
  (étape 3 de DEPLOY.md), puis le gestionnaire PM2 (`pm2 update`). Les deux en 24.22.1.
- [x] **Alertes Dependabot** (58) : `shadcn` passé en dépendance de développement, sous-dépendances signalées mises à jour
  (`npm update` ciblé). Aucune n'était dans le build de production. Build + lint verts, GitHub à 0 alerte ouverte.
- [x] **Mise à jour du VPS** (`apt-get dist-upgrade`, 62 paquets + 3 nouveaux, dont MariaDB 11.4.13 et Redis 8.10.2) :
  sauvegarde de toutes les bases avant (`/var/backups/mariadb-avant-maj-20261022-0343.sql.gz`), configurations
  conservées. Après : 16 sites aux mêmes codes qu'avant, aucun service en échec, MariaDB coupé ~1 min, naturofiche
  reconnecté seul (connexion, statut, fiche en 200).
- [ ] **Redémarrage du serveur** demandé par Ubuntu (AppArmor) ; une dizaine de services gardent d'anciennes
  bibliothèques en mémoire. Pas urgent : à faire à un creux, avec un instantané OVH avant, commande lancée par Alexandre.
  Constaté le 11/12/2026 (`uptime -s`) : le serveur a redémarré le 28/11 à 2 h 00 (heure de Toronto) et naturofiche
  est reparti par la crontab `@reboot`. Qui l'a lancé, et si l'avis d'Ubuntu est levé : non vérifié.
- [ ] Supprimer la sauvegarde `/var/backups/mariadb-avant-maj-20261022-0343.sql.gz` après quelques jours stables.
- [ ] Hors projet : n8n (Docker) tourne avec son propre Node 24.18.1, non couvert par la mise à jour de Node.

## Modèles 5.5 — 11/11/2026 (audit de sécurité du 11/11, `/maj-modeles`)

Audit : `claude-opus-4-8` (ingestion), `claude-sonnet-5` (vérification), `claude-haiku-4-5-20251001` (Q&A), encore
servis mais anciens. Cibles de la table du skill : Opus 5.5, Sonnet 5.5, Haiku 5.5.

- [x] `runStructured` : outil imposé → sortie structurée (`output_config.format`), en flux, erreur si `stop_reason`
  ≠ `end_turn`. Six appels adaptés (`toolName` → `nom`, `toolDescription` retiré).
- [x] Effort par phase (`EFFORT`) + marge de réflexion de 32 000 jetons ; recherche web Q&A : effort `low`, 8 000 jetons.
- [x] Valeurs par défaut du code, `.env.example`, `.env` local (ignoré par git), README, CLAUDE.md, leçons.
- [x] `tsc --noEmit`, `npm run lint`, `npm run build` : verts.
- [x] Essai réel complet en local (11/11, 13 h 56 → 14 h 07, heure de Toronto) : ingestion de F-354 + examen sur une
  base MariaDB 11.4 jetable (Docker), serveur `next dev`, puis base et fichiers du cours d'essai supprimés.
  - Parcours prêt en 11 min, aucune erreur dans le journal du serveur.
  - 59 sections (30 essentiel / 20 utile / 2 secondaire / 7 méta), 50 unités, 50 fiches (529 à 3 342 caractères).
  - Questions : 20/20 examen officiel validées, 99 quiz validés + 1 rejeté, 22 examen blanc validés.
  - Usage : Opus 5.5 16 appels (199 266 jetons d'entrée / 65 704 de sortie), Sonnet 5.5 12 appels (105 647 / 17 695).
    Au tarif de `claude-api` (`shared/models.md`), environ 2,11 $ + 0,39 $ = 2,50 $ US par ingestion.
  - Q&A Haiku 5.5 : mode cours 3,5 s ; mode cours + web 4,8 s sans recherche (le cours suffisait) et 6,5 s avec
    recherche (3 sources NIH citées). `web_search_20250305` fonctionne donc sur Haiku 5.5.
  - Pages tableau de bord, fiche, examen blanc, usage et Q&A : HTTP 200.
- [x] Audit du 11/11, dépendances : `npm update zod body-parser` (zod 4.4.3 → 4.6.7, body-parser 2.3.0 → 2.4.0, outils
  de développement absents du build). `tsc`, lint et build verts. Restent à surveiller : deepmerge-ts (passe par
  prisma 7, version majeure) et minimatch (attendre l'amont). SDK Anthropic 0.100 → 1.x : version majeure, non faite.
- [x] Mise en ligne le 11/11 à 14 h 13 (heure de Toronto), sur accord d'Alexandre : commits poussés, sauvegarde
  `~/sauvegardes/app-naturo-20261111-1912.tgz` (90 Mo, `.env` compris), envoi du build (même BUILD_ID que le local),
  trois lignes du `.env` serveur passées en 5.5, redémarrage PM2 en relisant le `.env` + `pm2 save`.
  - Avant : `claude-opus-4-8`, **`claude-sonnet-4-6`** (et non `claude-sonnet-5` comme le relevé de l'audit, fait sur
    le dépôt), `claude-haiku-4-5-20251001`.
  - Contrôles : le process tourne avec les trois modèles 5.5 (lu dans son environnement), Node 24.22.1 ; `/` → 307
    vers `/login` avec `x-robots-tag: noindex, nofollow` ; `POST /api/import` sans mot de passe → 401 ; journal
    d'erreurs PM2 vide depuis le redémarrage ; une vraie question au Q&A du cours actif → 200 en 2,3 s, source cours,
    et la page d'usage liste `claude-haiku-5-5`.
- [x] Options laissées à ma décision par Alexandre, **non appliquées** :
  - Bascule automatique en cas de refus (`fallbacks`, en-tête bêta) : aucun refus pendant l'essai réel ; un refus met
    le cours en `erreur` avec un message clair et se relance ; fonction en bêta qu'on ne peut pas provoquer pour la
    tester. À revoir si un refus survient sur un futur cours.
  - Audit des consignes (prompts) : résultats au niveau du run de juin, aucun défaut à corriger ; le valider coûterait
    une ingestion de plus et une relecture des fiches.

**Bilan.** Les trois modèles 5.5 tournent sur le vrai pipeline sans erreur : sorties structurées conformes aux schémas
(y compris les champs facultatifs de la vérification), marge de réflexion suffisante (aucun `stop_reason` autre que
`end_turn`), recherche web Q&A opérationnelle. Résultat comparable au run de juin (57 sections, 47 fiches, 27 appels).
Non fait : relecture du contenu des fiches par Alexandre, audit des consignes (prompts) écrites pour les anciens modèles.


## Dépendances propres — 11/11/2026 (suite de l'audit, demande d'Alexandre : « que tout soit clean »)

État mesuré (`npm audit`, 14 h 20) : 15 alertes (3 hautes, 10 modérées, 2 basses), quatre sources. Toutes viennent
d'outils de développement ; le SDK Anthropic est la seule pièce qui touche la production.

- [x] **Linter** (typescript-eslint, 6 alertes via minimatch 10) : même la dernière version (8.72.2) demande
  minimatch `^10.2.2`, corrigé seulement en 11.0.1. Surcharge npm `minimatch ^11.0.8` sous
  `@typescript-eslint/typescript-estree`. Contrôle : `npm run lint` vert, et une erreur volontaire toujours détectée.
- [x] **shadcn** (6 alertes ; `deepmerge` 4.3.1 n'a aucune version corrigée) : le code n'utilise que
  `@import "shadcn/tailwind.css"` (16 Ko, MIT). Copier ce fichier dans `src/app/`, retirer `shadcn` des dépendances
  (`npx shadcn@latest add …` reste possible). Contrôle : CSS compilé identique avant/après.
- [x] **deepmerge-ts** (3 alertes hautes, via `@prisma/config` 6.19.3 qui fige 7.1.5) : surcharge `deepmerge-ts 8.0.2`,
  la version qu'utilise Prisma 7.10.1 avec la même fonction. Contrôle : `prisma validate`, `generate`, `db push`
  sur base jetable. (Alternative : migration complète vers Prisma 7, chantier à part, selon le choix d'Alexandre.)
- [x] **SDK Anthropic 0.100.1 → 1.8.0** (passe à la version d'API `2026-10-21`) : suivre
  `claude-api/shared/api-version-migration.md` — inventaire (aucun `temperature`/`top_p`/`top_k`, pas de document
  côté assistant, pas de citations renvoyées en entrée, une seule clé, pas de proxy), lecture de la section
  TypeScript du guide officiel, mise à jour, `tsc`.
- [x] QA : `npm audit` à 0, `tsc`, lint, build ; essai réel en local selon le choix d'Alexandre.
- [x] Doc (CLAUDE.md, README, leçons), commits par chemins explicites.
  Choix d'Alexandre (14 h 21) : surcharge deepmerge-ts (pas Prisma 7), ingestion complète en local, mise en ligne dans
  la foulée si tout passe.
  - `npm audit` : 15 → **0**. shadcn retiré (202 paquets en moins). SDK 1.8.0 : `tsc` vert **sans modifier le code**
    (le guide n'exigeait rien pour nos appels). Lint vert, et une erreur volontaire reste détectée (minimatch 11).
    Build vert. CSS compilé : seule différence, une classe `.static` née d'un mot d'une leçon (voir leçons).
  - Prisma 6 avec deepmerge-ts 8.0.2 : `validate`, `generate`, `db push` sur base jetable : OK.
  - Essai réel (14 h 26 → 14 h 36) : 56 sections, 48 fiches, examen officiel 19 validées + 1 rejetée (comme en juin),
    quiz 92 + 4 rejetés, examen blanc 22. Q&A : cours 3,1 s ; cours + web sans recherche 5,1 s ; avec recherche
    7,2 s (2 sources NIH). Cinq pages en 200, journal sans erreur. Coût ≈ 2,35 $ US (Opus 1,98, Sonnet 0,38).
  - Le SDK 1.8.0 envoie `anthropic-version: 2026-10-21` et la clé en `Authorization: Bearer`
    (`node_modules/@anthropic-ai/sdk/client.js`). Licence du SDK : Apache 2.0 (MIT avant).
- [x] Mise en ligne le 11/11 à 14 h 39 (heure de Toronto) : sauvegarde `~/sauvegardes/app-naturo-20261111-1938.tgz`,
  build `icscsgs6B0DYmRcUW9Cjy` (embarque `anthropic-version: 2026-10-21`, plus aucune trace de `2023-06-01`),
  `.env` serveur inchangé (déjà en 5.5), redémarrage PM2 + `pm2 save`. Contrôles : process en ligne avec les trois
  modèles 5.5, Node 24.22.1 ; `/` → 307 + noindex ; import sans mot de passe → 401 ; aucune erreur au journal depuis le
  redémarrage ; une vraie question au Q&A du cours actif → 200 en 2,6 s, source cours (manganèse, terrain allergique).

**Bilan.** `npm audit` à 0, SDK Anthropic sur la version d'API courante, modèles 5.5 en production. Restent trois
surcharges npm à retirer quand l'amont suivra (voir CLAUDE.md, « Surcharges npm »).


## Next 16.4.5 et effect 3.22.1 — 11/12/2026 (audit de sécurité du 11/12, consigne du Chef Le Caribou)

Audit : next 16.4.2 a sept avis moyens (cache « use cache », runtime Edge, SVG dans l'optimiseur d'images, réponses
relayées), jugés non atteignables ici, mais Next tourne en production. effect 3.21.0 (CLI prisma, développement) : un avis.

- [x] Vérifier ce qui tourne en ligne : l'audit a vu un autre build que celui du 11/11 (ligne 383).
  Relevé sur le serveur (lecture seule, 11 h 53 heure de Toronto) : **pas de mise en ligne oubliée.** Le process
  `naturofiche` tourne sur le build du 11/11 (`.next/BUILD_ID` = `icscsgs6B0DYmRcUW9Cjy`, fichiers du 11/11 à 14 h 37,
  `next-server (v16.4.2)`), redémarré le 28/11 à 2 h 01 avec le serveur (démarrage du système à 2 h 00, crontab
  `@reboot`). Mais `/login` et `/import` sortent du cache de pages de Next (`.next/server/route-cache/`, écrit le
  17/10 à 22 h 36 par le build `h516yN82OfJArX56N1cBh`), et `/_not-found` d'un cache du 26/10 (build
  `_jW2IJRqQ4T68ncXz54jO`). Next lit ce cache avant la page du build, et son nom ne dépend que de la route : nos envois
  ne l'ont jamais remplacé. Ces pages pointent vers d'anciens fichiers JS et CSS restés sur le serveur. Correctif :
  étape 2 bis de `DEPLOY.md` (vider le dossier à chaque envoi).
- [x] `next` et `eslint-config-next` 16.4.2 → 16.4.5 ; surcharge `effect 3.22.1` sous `@prisma/config`.
- [x] `npm audit`, `prisma validate` + `generate`, `tsc`, lint, build.
  - Après la montée : deux alertes d'outils de développement restaient (cross-spawn 7.0.6, critique mais Windows
    seulement, via eslint ; minimatch 11.0.8, basse, sous typescript-estree). `npm update cross-spawn minimatch` :
    7.1.2 et 11.0.12, dans les plages déjà déclarées, seules lignes changées du verrou. `npm audit` : **0**.
  - `prisma validate`, `generate` : OK ; @prisma/config charge bien effect 3.22.1. `tsc`, lint : verts.
  - Build vert ; `.next/standalone` embarque next 16.4.5, `server.js` à la racine, aucun paquet `effect`.
- [x] Essai local du build de production sur une base MariaDB 11.4 jetable (Docker), puis base supprimée.
  11 h 57 → 11 h 58 : `node server.js` du build autonome, mot de passe d'essai, petit cours fabriqué par un script
  jetable. Sans connexion : `/` → 307 vers `/login` + noindex, `POST /api/import` et `/api/…/status` → 401, mauvais mot
  de passe → 401. Connecté : 9 pages et 2 routes en 200 (accueil, import, tableau de bord, fiche avec tableau,
  révision, examen, usage, Q&A, corrigé ; statut, historique Q&A), manifeste, `sw.js`, icône PNG par l'optimiseur
  d'images en 200 ; un SVG par l'optimiseur → 400 (attendu, `dangerouslyAllowSVG` désactivé). Écritures : progression
  (score 100, fiche suivante renvoyée), révision (boîtes 2 et 1), une vraie question au Q&A (Haiku 5.5, 2,0 s, source
  cours, 690/81 jetons journalisés). Journal du serveur : seule ligne, le refus du SVG demandé exprès. Le cache de
  pages se recrée bien à la première visite de `/login` et `/import`, sous les mêmes noms que sur le serveur.
  Conteneur, script et cache local supprimés ensuite.
- [x] Doc (CLAUDE.md, DEPLOY.md, leçons), commit et push.
- [x] Mise en ligne selon `tasks/DEPLOY.md`, sur l'accord d'Alexandre (« go », 12 h 01) : le 11/12 à 12 h 02 (heure de
  Toronto). Sauvegarde `~/sauvegardes/app-naturo-20261211-1701.tgz` (90 Mo, `.env` compris, lisible par `naturo`
  seul). Build envoyé : `UwtU6q5OQXi3R16xSRqBn`, celui de l'essai local ; trois envois en code 0 ; mêmes 33 paquets
  dans `node_modules` des deux côtés, aucun reste d'un ancien build ; `.env` serveur inchangé (daté du 11/11). Cache de
  pages vidé, redémarrage PM2 en relisant le `.env` + `pm2 save`.
  - Contrôles : process `next-server (v16.4.5)`, Node 24.22.1, mot de passe rempli, modèles 5.5 ; `/` → 307 vers
    `/login` + noindex ; `POST /api/import` → 401 ; mauvais mot de passe → 401 ; `/login` en ligne porte enfin le build
    envoyé ; icône par l'optimiseur d'images → 200. Connecté depuis le serveur (lecture seule) : accueil, tableau de
    bord, une fiche, révision, examen, usage, Q&A, import et statut du cours actif en 200. Journal d'erreurs : rien
    depuis le redémarrage. Le cache de pages s'est recréé avec le nouveau build (`/login`, `/import`).
  - Vu au passage, hors périmètre : 28 erreurs « Server Reference ID » et quelques « Failed to find Server Action »
    au journal entre le 14 et le 25/11, probablement des robots qui sondent Next (déduction, non creusé).

**Bilan.** Next 16.4.5 en production, `npm audit` à 0, surcharge effect en place. Le build « inconnu » vu par l'audit
était le cache de pages de Next, laissé par le build du 17/10 ; il se vide désormais à chaque envoi (étape 2 bis).
Ménage fait sur l'accord d'Alexandre (12 h 04) : les cinq archives antérieures de `~/sauvegardes` supprimées (deux du
17/10, deux du 11/11, `node_modules.npm-failed-…`, environ 400 Mo). `app-naturo-20261211-1701.tgz` supprimée à son
tour sur son accord (12 h 37), après contrôle (app en ligne, un seul redémarrage, le mien, journal d'erreurs intact
depuis le 25/11). `~/sauvegardes` est vide.
