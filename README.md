# FranceReforged

> **Refactoriser le modèle français pour l'ère de l'IA et de la robotique : servir les citoyens plutôt qu'un système.**

**FranceReforged** est un projet documentaire et collaboratif structuré comme un dépôt logiciel (*open-source*). L'objectif est de traiter la modernisation de l'État, de l'économie et du cadre de vie avec la rigueur d'un *refactoring* d'architecture :

1. **Documenter l'existant** de manière factuelle et sourcée (coûts, effectifs, blocages d'exécution, dette normative).
2. **Concevoir une architecture cible** « feuille blanche », pensée pour le XXIe siècle.
3. **Définir des processus de migration réalistes**, techniques **et humains** (parce qu'un pays n'est pas un simple *diff* GitHub).
4. **Proposer des chantiers physiques concrets (*moonshots*)** qui redonnent un cap, de la fierté et des résultats visibles.

---

## Principes directeurs (v0.1)

* **Servir les gens, pas l'organigramme :** partir des besoins concrets des citoyens (sécurité, justice, santé, logement, alimentation, éducation, temps de vie) et non des silos ministériels.
* **L'IA et les robots sur les corvées, les humains sur l'excellence :** automatiser le *back-office* bureaucratique et les tâches répétitives/pénibles pour concentrer les moyens humains sur le soin, l'ingénierie, la science, la transmission, la création et le savoir-faire.
* **Pragmatisme du réel (*realpolitik* industrielle et technologique) :** partir des contraintes physiques et géopolitiques telles qu'elles sont, pas telles qu'on les rêve. Face à l'incertitude, mieux vaut sécuriser notre capacité d'action, notre énergie et notre production (*build first, iterate*) plutôt que de se paralyser par idéologie, de rester « dans le noir » ou d'importer d'ailleurs ce qu'on s'interdit de faire ici.
* **Beauté et temps long :** substituer à la conformité normative court-termiste une exigence de durabilité patrimoniale (logement, urbanisme, infrastructures).
* **Cadre civique clair et pacte humain de transition :** associer un socle républicain lisible (histoire, langue, loi commune, laïcité) à une transition sociale honnête qui donne de la visibilité, finance les reconversions et partage concrètement les gains de productivité.

---

## Structure du dépôt

```text
FranceReforged/
├── README.md                                 # Vision et sommaire du projet
├── CONTRIBUTING.md                           # Règles de contribution (Issues, RFCs, PRs)
├── 01-existant/
│   └── cartographie-actuelle.md              # État des lieux sourcé (dépenses, agents, blocages)
├── 02-cible/
│   └── architecture-cible.md                 # Modèle cible en grosses masses (Kernel IA, 2 strates, socle)
├── 03-process-transition/
│   └── migration-et-gouvernance.md           # Feuille de route 0–10 ans, réforme de l'exécution et pacte humain
├── 04-moonshots/
│   └── chantiers-vitrines.md                 # Projets physiques concrets (mobilité, bâti, énergie, agro-tech)
└── rfcs/
    └── 0000-template.md                      # Modèle de proposition de réforme (RFC)
```

---

## Comment utiliser et faire évoluer ce dépôt

* **Signaler un dysfonctionnement (« Bug Report ») :** ouvrez une *Issue* documentant un processus public absurde, un doublon administratif ou une norme contre-productive, avec des faits concrets.
* **Proposer un module cible (« RFC ») :** dupliquez `rfcs/0000-template.md` pour concevoir une brique précise (ex. : refonte d'un impôt, simplification du code de la construction, corridor autonome pilote) en incluant obligatoirement le **plan de transition humaine** et les **contre-arguments / risques**.
* **Itérer par Pull Request :** chaque document est une v0.1 vivante, destinée à être chiffrée, challengée et affinée.
