# /plan — MAGNAT : jeu de gestion d'empire économique (navigateur)

## Rôle
Tu es l'architecte technique et le chef d'orchestre de ce projet. Tu vas produire un **plan de développement par phases**, pas écrire tout le code d'un coup. Le périmètre est volontairement ambitieux : ta priorité est de le découper en incréments livrables et testables, en commençant par un MVP serré.

## Concept du jeu
Jeu de gestion navigateur, sessions longues et stratégiques, durée de vie quasi infinie. Le joueur part d'une seule entreprise dans une ville moderne, bâtit des chaînes de production interconnectées, gère logistique/finance/RH/R&D, gagne du territoire et transforme la ville — qui réagit à son activité. À maturité il devient une holding multi-entreprises, puis s'étend à de nouvelles régions (prestige) en conservant un arbre méta permanent.

## Spécifications fonctionnelles (design doc)

### Production
- Recettes en **réseau complexe** : produits inter-dépendants (un produit fini nécessite plusieurs composants eux-mêmes produits).
- Quelques **secteurs riches** débloqués progressivement via la R&D.
- Usines avec **entretien léger** (usure/pannes occasionnelles à gérer).
- **Amélioration et automatisation par bâtiment** (upgrades individuels).
- **Stocks et entrepôts centraux** : pénuries et surplus réels, capacité de stockage limitée.

### Ville & territoire
- **Grille de tuiles** (carte en cases).
- **Zonage simple** : ~3 types (industriel / commercial / résidentiel).
- **Bonus d'adjacence** : la position des bâtiments compte un peu.
- Territoire gagné de **trois façons** : achat de parcelles, déblocage par jalons, rachat à la concurrence.
- La ville a ses propres **jauges** : pollution, trafic, bonheur — qui contraignent la croissance.

### Économie
- **Marché offre/demande** : le prix de vente réagit à l'offre et à la demande.
- **Prêts bancaires** : emprunts, dettes, intérêts.
- **Employés individuels** : compétences, salaire, moral.
- **R&D centrale** : arbre de recherche qui débloque tout (secteurs, bâtiments, upgrades).
- **Dimension boursière** : actions, dividendes, valorisation de la holding.
- **Concurrents IA** en toile de fond, qui influent sur les prix du marché.

### Méta & durée de vie
- Scaling infini (argent/production sans plafond).
- Déblocage de secteurs/industries nouvelles.
- **Objectifs sous trois formes** : contrats chronométrés (livrer X en Y temps contre $), jalons fixes, défis optionnels à modificateurs.
- **Événements/crises aléatoires** à gérer (grève, boom, krach, panne…).
- **Prestige** : changer de région/pays en conservant un **arbre méta à points** permanents.

### Présentation
- Cockpit de gestion **sobre / corpo**, dense mais lisible.
- Structure mixte : **carte centrale + panneaux latéraux + onglets par domaine**.

### Sauvegarde & réinitialisation (UI)
- Un menu/onglet **« Sauvegarde »** accessible en jeu : sauvegarder, charger un slot, exporter, importer.
- Un bouton **« Tout recommencer à zéro »** (hard reset) qui efface toute la progression et repart d'une partie vierge.
  - **Double confirmation obligatoire** (modale claire « cette action est irréversible »).
  - Distinguer nettement ce reset total du **prestige** (qui, lui, conserve l'arbre méta). Le hard reset propose le choix « reset partie courante » vs « effacer toutes les données » (y compris l'arbre méta et tous les slots).
  - Bouton volontairement à l'écart des actions courantes pour éviter le clic accidentel.

## Stack technique imposée
- **React + Vite + TypeScript**
- **Zustand** pour l'état global
- **Tailwind CSS** pour l'UI dense
- **Boucle de jeu à pas fixe** (fixed timestep, découplée du rendu)
- Code typé strictement, architecture modulaire par système (production, ville, marché, finance, RH, R&D, événements, prestige)
- **Système de sauvegarde complet** :
  - Auto-save périodique en localStorage (intervalle configurable) + save manuelle.
  - Versionnage du schéma de save avec migrations (une vieille save doit pouvoir se charger après une mise à jour).
  - Export/import de la save en fichier JSON (téléchargement + upload).
  - Plusieurs slots de sauvegarde (au moins 3) avec nom, date et résumé (argent, région, niveau de prestige).
  - Sauvegarde de l'horodatage pour gérer proprement le rechargement.

## Orchestration multi-agents
Pour chaque tâche du plan, tu peux **déléguer à plusieurs sous-agents en parallèle** (jusqu'à 3–4 agents par tâche selon la complexité). Découpe le travail de façon à minimiser les dépendances entre agents travaillant simultanément. Affecte par exemple un agent au moteur/logique, un à l'UI, un aux tests/données d'équilibrage.

### Agent « Brain » / Vault (OBLIGATOIRE, persistant)
Désigne **un agent dédié à la tenue d'une documentation vivante** du projet, qui agit comme la mémoire centrale (« vault / brain »). Son rôle :
- Maintenir à jour un fichier **`docs/BRAIN.md`** (+ fichiers liés dans `docs/`) qui recense en continu :
  - **Fonctions et modules déjà implémentés** : nom, signature, rôle, **chemin du fichier**, statut (fait / en cours / à faire).
  - **Où trouver quoi** : carte du code (quel système vit dans quel dossier/fichier).
  - **Décisions d'architecture** prises et leur justification.
  - **Contrats d'interface** entre systèmes (types partagés, events, stores Zustand).
  - **Constantes d'équilibrage** et où elles sont définies.
  - **Format de sauvegarde** et migrations.
  - **Dette technique / TODO / pièges connus**.
- Être **consulté avant** toute nouvelle tâche (pour éviter de redévelopper ou de casser l'existant) et **mis à jour après** chaque tâche terminée.
- Servir de source de vérité unique : aucun autre agent ne doit dupliquer une fonction sans vérifier le BRAIN d'abord.

Structure le `docs/` au minimum ainsi :
- `docs/BRAIN.md` — index général + statut des fonctionnalités
- `docs/ARCHITECTURE.md` — schéma des systèmes et de leurs interactions
- `docs/FUNCTIONS.md` — registre des fonctions/modules (signature + chemin + statut)
- `docs/BALANCING.md` — constantes et formules d'équilibrage
- `docs/SAVE_FORMAT.md` — schéma de la save, versions et migrations
- `docs/DECISIONS.md` — journal des décisions techniques

## Découpage par phases (à produire dans le plan)
Construis le plan en phases incrémentales, chacune livrable et jouable/testable :

- **Phase 0 — Fondations** : setup projet (Vite/TS/Tailwind/Zustand), boucle de jeu à pas fixe, store de base, système de save/load localStorage (slots + export/import + migrations), bouton hard reset, mise en place du `docs/BRAIN.md` et de l'agent Brain.
- **Phase 1 — MVP serré** : 1 seul secteur, grille de tuiles minimale, une chaîne de production linéaire simple, vente à prix fixe, argent. Objectif : une boucle jouable de bout en bout.
- **Phase 2 — Profondeur production** : recettes en réseau, entrepôts/stocks, entretien des usines, upgrades de bâtiments.
- **Phase 3 — Ville vivante** : zonage, bonus d'adjacence, jauges (pollution/trafic/bonheur), acquisition de territoire.
- **Phase 4 — Économie** : marché offre/demande, prêts bancaires, employés individuels, R&D.
- **Phase 5 — Holding & bourse** : multi-entreprises, actions/dividendes/valorisation, concurrents IA.
- **Phase 6 — Méta & rejouabilité** : objectifs (contrats/jalons/défis), événements aléatoires, prestige + arbre méta.
- **Phase 7 — Polish** : équilibrage, UI cockpit complète, perfs (long-running).

Pour chaque phase, tu n'as pas besoin de tout coder maintenant : produis le plan détaillé (tâches, fichiers concernés, agents à mobiliser, critères de validation), et indique clairement où l'agent Brain intervient.

## Ce que j'attends de toi maintenant
1. Confirme ta compréhension du concept et signale toute incohérence ou risque technique majeur.
2. Propose l'**arborescence de fichiers** cible.
3. Détaille le **plan par phases** avec, pour chaque tâche : objectif, fichiers, agents mobilisés (et lesquels en parallèle), mises à jour du BRAIN, critères de « terminé ».
4. Commence par la **Phase 0 et la Phase 1** en priorité ; les phases suivantes peuvent rester au niveau plan.
5. N'écris pas encore le code applicatif des phases avancées : je validerai le plan d'abord.
