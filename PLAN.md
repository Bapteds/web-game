# MAGNAT — Plan de développement par phases

## Context
Projet **vierge** (`/home/bapt/projects/revision_app`, seul `prompt.md` présent, pas de git au départ). Objectif : jeu de gestion d'empire économique navigateur, sessions longues, scaling quasi-infini. Stack imposée : **React + Vite + TS strict + Zustand + Tailwind**, boucle de jeu à **pas fixe découplée du rendu**, rendu carte en **PixiJS** (choix validé), save complète (slots/export/import/migrations/auto-save), hard reset à double confirmation distinct du prestige. Architecture modulaire par système. Un **agent Brain** tient `docs/` comme source de vérité unique.

## Compréhension & risques techniques majeurs
- **Concept cohérent.** Risques à cadrer dès le début :
  1. **Pas fixe + scaling infini** : utiliser `bigint` ou un wrapper grand-nombre (mantisse/exposant) dès le store, sinon refonte douloureuse en Phase 5. → décision Phase 0.
  2. **Catch-up offline** : à la reprise, simuler N ticks ratés peut geler l'onglet. → plafonner + résumé "production hors-ligne", pas de boucle naïve.
  3. **Déterminisme save** : la save doit reproduire l'état exactement → état sérialisable pur, pas de closures/objets Pixi dans le store Zustand. Pixi = couche de rendu read-only de l'état.
  4. **Migrations** : versionner le schéma dès le slot v1, sinon saves cassées à chaque évolution.
  5. **Perf long-running** : marché/IA/employés en boucle → budgéter les systèmes par tick, profiler tôt.
  6. **Pixi ↔ React** : Pixi monté une fois, piloté par subscriptions Zustand sélectives (pas de re-render React de la carte).

## Arborescence cible
```
revision_app/
├─ index.html
├─ package.json  vite.config.ts  tsconfig.json  tailwind.config.ts  postcss.config.js
├─ docs/
│  ├─ BRAIN.md  ARCHITECTURE.md  FUNCTIONS.md  BALANCING.md  SAVE_FORMAT.md  DECISIONS.md
├─ public/
└─ src/
   ├─ main.tsx  App.tsx  index.css
   ├─ core/                      # moteur agnostique du jeu
   │  ├─ loop.ts                 # fixed timestep + accumulateur
   │  ├─ bignum.ts               # grands nombres
   │  ├─ rng.ts                  # PRNG seedé déterministe
   │  └─ time.ts                 # horodatage, catch-up offline
   ├─ store/
   │  ├─ index.ts                # store racine Zustand (combine slices)
   │  ├─ types.ts                # GameState global, types partagés
   │  └─ slices/                 # 1 slice par système
   │     ├─ economy.ts production.ts city.ts market.ts finance.ts
   │     ├─ hr.ts research.ts events.ts meta.ts ui.ts
   ├─ systems/                   # logique pure par tick (state in → state out)
   │  ├─ production.ts city.ts market.ts finance.ts hr.ts
   │  ├─ research.ts events.ts prestige.ts ai.ts
   ├─ save/
   │  ├─ schema.ts               # SAVE_VERSION, type SaveData
   │  ├─ serialize.ts  storage.ts  slots.ts
   │  ├─ migrations/index.ts + vN_to_vN+1.ts
   │  └─ exportImport.ts
   ├─ data/                      # constantes d'équilibrage (data-driven)
   │  ├─ recipes.ts buildings.ts research.ts events.ts balancing.ts
   ├─ render/                    # PixiJS
   │  ├─ PixiCanvas.tsx          # monte l'app Pixi, bridge store→scène
   │  ├─ scene.ts  tiles.ts  buildingsLayer.ts  interaction.ts
   ├─ ui/
   │  ├─ layout/ (Cockpit, Sidebar, Topbar, TabBar)
   │  ├─ panels/ (Production, City, Market, Finance, HR, Research, Save)
   │  ├─ components/ (Modal, ConfirmDialog, Gauge, ResourceBadge…)
   │  └─ save/ (SavePanel, HardResetModal)
   ├─ hooks/  utils/
   └─ tests/                     # vitest : systems, save/migrations, bignum, loop
```

## Rôle de l'agent Brain (persistant, toutes phases)
- **Avant chaque tâche** : consulté pour éviter doublons/casse (lit `FUNCTIONS.md`/`ARCHITECTURE.md`).
- **Après chaque tâche** : met à jour `BRAIN.md` (statut features), `FUNCTIONS.md` (signature+chemin+statut), `ARCHITECTURE.md` (interactions), `BALANCING.md`, `SAVE_FORMAT.md`, `DECISIONS.md`.
- Seul autorisé à arbitrer les contrats d'interface (types partagés, events, shape des slices). Aucun agent ne crée une fonction sans vérifier le Brain.

---

## PHASE 0 — Fondations  *(priorité, détaillée)*
But : squelette qui tourne, boucle à pas fixe, store, save/load complète, hard reset, docs initialisés.

| # | Tâche | Fichiers | Agents (∥ = parallèle) | Done |
|---|---|---|---|---|
|0.1|Setup Vite+TS strict+Tailwind+Zustand, lint/format, vitest|`package.json`, configs, `main.tsx`, `App.tsx`, `index.css`|**A-Infra**|`npm run dev` OK, build OK, page vide stylée, `tsc --strict` clean|
|0.2|Brain init : 6 fichiers `docs/`|`docs/*`|**A-Brain** (∥ avec 0.1)|6 fichiers présents avec structure + conventions d'interface|
|0.3|Core moteur : `loop.ts` (fixed timestep+accumulateur, découplé RAF), `bignum.ts`, `rng.ts` seedé, `time.ts` catch-up plafonné|`src/core/*` + tests|**A-Engine**|tests loop/bignum/rng verts ; tick déterministe ; pause/vitesse|
|0.4|Store racine + slices vides typées + `GameState` + sélecteurs|`src/store/*`|**A-Engine**|state typé strict, devtools, slices combinées|
|0.5|Save system : `schema.ts` (SAVE_VERSION=1), serialize, storage localStorage, ≥3 slots (nom/date/résumé argent+région+prestige), auto-save configurable, export/import JSON, framework de migrations + 1 migration factice testée|`src/save/*` + tests|**A-Save** (∥ avec 0.3/0.4 une fois types figés par Brain)|sauver/charger/exporter/importer/migrer testés (vitest) ; auto-save visible|
|0.6|UI Save + Hard reset : `SavePanel`, `HardResetModal` (double confirmation, "irréversible"), choix *reset partie courante* vs *effacer toutes données (méta+slots)*, bouton à l'écart|`src/ui/save/*`, `ui/components/ConfirmDialog`|**A-UI**|reset partie ≠ prestige ; double confirm obligatoire ; impossible par clic accidentel|
|0.7|Bridge Pixi minimal : `PixiCanvas` monte une app Pixi vide réactive au store|`src/render/PixiCanvas.tsx`, `scene.ts`|**A-UI**|canvas Pixi affiché, resize OK, 0 fuite au démontage|

**Parallélisme 0** : A-Infra + A-Brain d'abord ; puis A-Engine ∥ A-Save (après gel des types par Brain) ; puis A-UI.
**Brain** : crée docs (0.2), fige contrats store/save, log décisions bignum & catch-up & "Pixi read-only".
**Critère phase** : app démarre, boucle tourne (compteur de ticks), on sauve/charge/exporte/importe, hard reset fonctionne, docs à jour.

## PHASE 1 — MVP serré  *(priorité, détaillée)*
But : **boucle jouable de bout en bout** — 1 secteur, grille minimale, chaîne linéaire (ex. matière→composant→produit fini), vente à prix fixe, argent.

| # | Tâche | Fichiers | Agents | Done |
|---|---|---|---|---|
|1.1|Données : 1 secteur, ~3 produits chaîne linéaire, 2-3 bâtiments|`data/recipes.ts`, `data/buildings.ts`, `data/balancing.ts`|**A-Data**|recettes typées, équilibrage initial doc dans `BALANCING.md`|
|1.2|Système production (tick) : consomme intrants→produit sortants, file par bâtiment, argent|`systems/production.ts`, `store/slices/production.ts`+`economy.ts`+tests|**A-Engine**|tick produit/consomme correctement (tests), argent monte|
|1.3|Vente prix fixe|`systems/finance.ts` (ou economy), `slices/finance.ts`|**A-Engine**|stock vendu → cash, testé|
|1.4|Grille Pixi : tuiles, placement bâtiment, sélection/hover|`render/tiles.ts`,`buildingsLayer.ts`,`interaction.ts`|**A-Render**|cliquer une tuile place un bâtiment, état reflété|
|1.5|Cockpit MVP : Topbar (cash, vitesse), panneau Production, panneau placement|`ui/layout/*`, `ui/panels/Production*`|**A-UI**|jouer sans toucher au code ; lisible/corpo|
|1.6|Intégration save Phase 1 : production/ville sérialisées + migration v1→v2|`save/schema.ts`,`save/migrations/*`|**A-Save**|partie Phase 1 sauve/recharge à l'identique|

**Parallélisme 1** : A-Data ∥ A-Engine (contrats Data figés par Brain) ; A-Render ∥ A-UI ensuite ; A-Save en clôture.
**Brain** : enregistre signatures systems, format recipes, bump SAVE_VERSION, contrat render↔store.
**Critère phase** : on place des bâtiments, la chaîne produit, on vend, le cash grimpe, on sauve/recharge — **jouable de bout en bout**.

---

## PHASES 2→7 — niveau plan (à détailler à leur ouverture)

- **Phase 2 — Profondeur production** : recettes en réseau (graph de dépendances), entrepôts/capacité limitée (pénuries/surplus réels), entretien/usure/pannes, upgrades & automatisation par bâtiment. Fichiers : `systems/production.ts`, `data/recipes.ts`, `slices/production.ts`, UI entrepôts/upgrades. Agents : A-Engine (graph+entretien) ∥ A-Data (réseau recettes) ∥ A-UI (stocks/upgrades). Brain : doc graphe de prod + formules usure. Done : pénuries propagées, upgrades effectifs, save migrée.
- **Phase 3 — Ville vivante** : zonage (indus/com/résid), bonus d'adjacence, jauges pollution/trafic/bonheur contraignant la croissance, acquisition territoire (achat parcelle / jalon / rachat concurrent). Agents : A-Engine (jauges+adjacence) ∥ A-Render (zonage carte) ∥ A-UI (panneau ville). Brain : modèle jauges. Done : jauges réagissent et limitent, territoire extensible.
- **Phase 4 — Économie** : marché offre/demande (prix dynamiques), prêts/dettes/intérêts, employés individuels (compétence/salaire/moral), R&D centrale (arbre débloquant secteurs/bâtiments/upgrades). Agents : A-Engine (marché+finance+RH) ∥ A-Data (arbre R&D) ∥ A-UI (panneaux marché/banque/RH/R&D). Brain : formules prix & arbre. Done : prix bougent, prêts gérés, R&D débloque.
- **Phase 5 — Holding & bourse** : multi-entreprises, actions/dividendes/valorisation, concurrents IA influant les prix. Risque bignum confirmé ici. Agents : A-Engine (holding+bourse) ∥ A-AI (concurrents) ∥ A-UI. Brain : modèle valorisation. Done : holding consolidée, IA active.
- **Phase 6 — Méta & rejouabilité** : objectifs (contrats chronométrés / jalons / défis à modificateurs), événements/crises aléatoires (RNG seedé), **prestige** + arbre méta à points permanents (conservé au reset de région, distinct du hard reset). Agents : A-Engine (prestige+events+objectifs) ∥ A-Data (events/objectifs) ∥ A-UI. Brain : règles prestige vs hard reset. Done : prestige conserve l'arbre méta, events gérables.
- **Phase 7 — Polish** : équilibrage global, cockpit complet (carte centrale + panneaux latéraux + onglets), perfs long-running (budgets par tick, profiling Pixi, catch-up offline robuste). Agents : A-Perf ∥ A-UI ∥ A-Data(équilibrage). Done : session longue stable, UI complète, 60fps rendu / tick stable.

## Vérification (Phase 0/1)
1. `npm install && npm run dev` → app démarre, canvas Pixi visible, compteur de ticks avance (boucle à pas fixe), pause/vitesse OK.
2. `npm test` (vitest) → verts : `core/loop`, `core/bignum`, `core/rng`, `save/serialize`, `save/migrations` (v1→v2), `systems/production`.
3. Manuel : placer bâtiments → chaîne produit → vente → cash grimpe.
4. Save : créer 2 slots, recharger → état identique ; export JSON → réimport ; charger une save v1 → migrée sans erreur.
5. Hard reset : double confirmation, *reset partie* garde l'arbre méta, *effacer tout* vide slots+méta — vérifié distinct du prestige.
6. `tsc --noEmit` strict clean ; `docs/BRAIN.md` reflète l'état réel (features + signatures + chemins).
