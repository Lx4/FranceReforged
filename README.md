# FranceReforged

> **Refactoriser le modèle français pour l'ère de l'IA et de la robotique : servir les citoyens plutôt qu'un système.**

**FranceReforged** est un projet documentaire et collaboratif structuré comme un dépôt logiciel (*open-source*). L'objectif est de traiter la modernisation de l'État, de l'économie et du cadre de vie avec la rigueur d'un *refactoring* d'architecture :

1. **Documenter l'existant** de manière factuelle et sourcée (coûts, effectifs, blocages d'exécution, dette normative).
2. **Concevoir une architecture cible** « feuille blanche », pensée pour le XXIe siècle.
3. **Définir des processus de migration réalistes**, techniques **et humains** (parce qu'un pays n'est pas un simple *diff* GitHub).
4. **Proposer des chantiers physiques concrets (*moonshots*)** qui redonnent un cap, de la fierté et des résultats visibles.

---

## Principes directeurs (v0.2)

* **Servir les gens, pas l'organigramme :** partir des besoins concrets des citoyens (sécurité, justice, santé, logement, alimentation, éducation, temps de vie) et non des silos ministériels.
* **Capacités IA sans plafond, humains aux commandes (*Human in Control*) :** mobiliser tout le potentiel de l'IA et de la robotique — des tâches répétitives jusqu'aux frontières de la science, de la médecine et de l'ingénierie — sans brider leurs capacités, tout en gardant les humains maîtres des objectifs, des arbitrages de valeurs, du contrôle démocratique/souverain et du sens de la vie vécue.
* **Confiance par défaut au marché et aux acteurs de terrain :** philosophie libérale par défaut — libérer l'initiative, la concurrence et la responsabilité locale ; n'ajouter de régulation qu'en cas de défaillance prouvée et la soumettre à évaluation.
* **Pragmatisme du réel (*realpolitik* industrielle et technologique) :** partir des contraintes physiques et géopolitiques telles qu'elles sont, pas telles qu'on les rêve. Face à l'incertitude, mieux vaut sécuriser notre capacité d'action, notre énergie et notre production (*build first, iterate*) plutôt que de se paralyser par idéologie, de rester « dans le noir » ou d'importer d'ailleurs ce qu'on s'interdit de faire ici.
* **Verrouillage de l'exécution :** concevoir des mécanismes anti-dilution (*sunset clauses*, suivi contraignant des audits de la Cour des comptes, séquençage dépenses/impôts, équipes hors silos) pour éviter l'écart classique entre programme affiché et réalité.
* **Beauté et temps long :** substituer à la conformité normative court-termiste une exigence de durabilité patrimoniale (logement, urbanisme, infrastructures).
* **Cadre civique clair et pacte humain de transition :** associer un socle républicain lisible (histoire, langue, loi commune, laïcité) à une transition sociale honnête qui donne de la visibilité, finance les reconversions et partage concrètement les gains de productivité.

---

## Structure du dépôt

```text
FranceReforged/
├── README.md                                 # Vision et sommaire du projet
├── CONTRIBUTING.md                           # Règles de contribution (Issues, RFCs, PRs)
├── 01-existant/
│   ├── cartographie-actuelle.md              # Vue macro sourcée (dépenses, agents, blocages)
│   └── diagnostics-execution/                # Fiches d'audit structurées (base pour futurs artefacts)
│       ├── 00-index.md                       # Index + paradoxe du suivi de la Cour des comptes
│       ├── education-nationale.md            # Effectifs, pensions, attractivité, heures perdues
│       ├── hopital-public.md                 # Admin vs soignants, bureaucratisation du soin
│       ├── it-public-et-normes.md            # Guichet unique INPI, ESN, construction neuve
│       ├── finances-publiques-et-promesses.md # Fossé d'exécution 2017–2026
│       └── retraites-et-protection-sociale.md # Le cœur de la dépense : gestion vs prestations
├── 02-cible/
│   └── architecture-cible.md                 # Modèle cible en grosses masses (Kernel IA, 2 strates, socle)
├── 03-process-transition/
│   ├── migration-et-gouvernance.md           # Feuille de route 0–7 ans et pacte humain de transition
│   ├── verrous-execution.md                  # Les 6 garde-fous anti-dilution (sunset clauses, audits...)
│   └── faisabilite-institutionnelle.md       # Niveau de norme requis par mesure (décret → Constitution → UE)
├── 04-moonshots/
│   └── chantiers-vitrines.md                 # Projets physiques concrets (mobilité, bâti, énergie, agro-tech)
├── rfcs/
│   ├── 0000-template.md                      # Modèle de proposition de réforme (RFC)
│   └── 0001-remplacement-court-etablissement.md # Première RFC : absences courtes gérées par l'établissement
└── revues/
    └── 2026-11-28-revue-v0.1.md              # Revue critique de la v0.1 et décisions ouvertes
```

---

## Comment utiliser et faire évoluer ce dépôt

* **Signaler un dysfonctionnement (« Bug Report ») :** ouvrez une *Issue* documentant un processus public absurde, un doublon administratif ou une norme contre-productive, avec des faits concrets.
* **Proposer un module cible (« RFC ») :** dupliquez `rfcs/0000-template.md` pour concevoir une brique précise (ex. : refonte d'un impôt, simplification du code de la construction, corridor autonome pilote) en incluant obligatoirement le **plan de transition humaine** et les **contre-arguments / risques**.
* **Itérer par Pull Request :** chaque document est une v0.1 vivante, destinée à être chiffrée, challengée et affinée.
