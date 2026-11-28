---
id: diag-retraites-protection-sociale
secteur: Retraites et protection sociale
statut: v0.1 (ajout revue v0.2)
sources_principales: [COR, DREES, INSEE]
artefacts_cibles: [decomposition-1000-euros-protection-sociale, simulateur-parametres-retraites, comparatif-frais-de-gestion-vs-prestations]
---

# Diagnostic d'exécution — Retraites et protection sociale

Cette fiche comble le principal angle mort du dépôt : le bloc qui pèse le plus lourd dans la dépense publique est celui que l'architecture cible traite le moins.

## 1. Données clés

Chiffres relevés dans les synthèses des publications citées ; à recouper dans les PDF avant tout usage public.

* **Retraites (COR, rapport annuel de juin 2026) :** ~**422 Md€ en 2025**, soit **14,1 % du PIB** et **24,3 % de l'ensemble des dépenses publiques**. Projection : stabilité jusque vers 2045, puis hausse vers 15,3 % du PIB en 2070. Le rapport de juin 2025 donnait 407 Md€ et 13,9 % du PIB pour 2024.
* **Ensemble des prestations sociales (DREES, comptes de la protection sociale, édition 2025) :** ~**932,5 Md€ en 2024**, soit **31,9 % du PIB**, contre 27,3 % en moyenne dans l'UE-27. Hausse de 4,8 % en 2024, plus rapide que celle des ressources (+3,9 %).
* **Concentration :** les risques **vieillesse-survie et santé** représentent **~80 %** des prestations. Le risque famille pèse ~65,8 Md€, le risque pauvreté-exclusion ~34,0 Md€.
* **Frais de gestion du système de santé (DREES, comptes nationaux de la santé) :** ~**15,7 Md€ en 2022**, dont ~6,7 Md€ pour les régimes de base ; les organismes complémentaires représentaient ~7,5 Md€ en 2018 (dont une part importante de frais d'acquisition et de marketing, non comparables aux coûts des régimes de base).

---

## 2. Mythe vs Réalité

* **Le cliché fréquent :** « En automatisant la bureaucratie sociale avec l'IA, on finance la baisse des prélèvements. »
* **La réalité documentée :** les frais de gestion se comptent en dizaines de milliards, les prestations en centaines. Même une division par deux des coûts de gestion de la santé (~8 Md€) représenterait moins de 1 % des prestations sociales. **L'automatisation améliore la qualité de service et le non-recours, elle ne change pas l'ordre de grandeur de la dépense.** Celle-ci dépend de paramètres politiques : âge de départ, durée de cotisation, indexation des pensions, niveau de remboursement, périmètre des aides.
* **Le cliché symétrique :** « La dépense sociale française est un gaspillage. » L'essentiel est versé directement aux ménages sous forme de pensions et de remboursements de soins ; le choix français est un niveau élevé de mutualisation, pas une fuite administrative.

---

## 3. Les 4 causes racines

1. **Démographie :** la hausse du nombre de retraités par rapport aux cotisants est la première force de la trajectoire (ratio exact à sourcer dans le rapport du COR).
2. **Paramètres décidés par à-coups politiques :** réformes successives (1993, 2003, 2010, 2014, 2023) sans règle de pilotage stable, chacune rouvrant un conflit social.
3. **Complexité des régimes et des minima sociaux :** une quarantaine de régimes de retraite et des prestations aux bases ressources différentes, d'où erreurs, indus et non-recours. C'est ici, et seulement ici, que le socle *Once-Only* et le moteur fiscal-social unifié de la cible apportent un gain direct.
4. **Dualité assurance maladie obligatoire / complémentaires :** double traitement des mêmes dossiers, avec deux structures de frais de gestion.

---

## 4. Leviers et arbitrages (pistes pour RFC)

Contrairement aux autres fiches, les leviers principaux sont ici des **choix de répartition entre générations et entre groupes sociaux**, pas des corrections d'exécution. Le dépôt doit les présenter comme des options chiffrées, pas comme un refactoring neutre.

* **Leviers d'exécution (dans le périmètre naturel du projet) :**
  * Versement automatique des droits à partir des données déjà détenues (réduction du non-recours et des indus).
  * Convergence des bases ressources des prestations vers une définition unique, préalable à tout moteur *Rules as Code*.
  * Réduction du double traitement obligatoire / complémentaire.
* **Leviers paramétriques (choix politiques à assumer et chiffrer) :**
  * Règle de pilotage automatique des retraites (âge ou durée indexés sur l'espérance de vie, comme en Suède ou aux Pays-Bas) contre réformes ponctuelles.
  * Règle d'indexation des pensions (prix, salaires, ou mixte).
  * Part de capitalisation collective en complément de la répartition.
  * Périmètre du panier de soins remboursé et place de la prévention.
* **Point de cohérence avec le verrou 2 :** toute baisse de prélèvement promise par le projet doit désigner lequel de ces paramètres la finance.

---

## 5. Idées d'artefacts à générer depuis cette fiche

* **Graphique « Gestion vs prestations »** : la taille réelle des frais de gestion à côté des prestations versées, pour dégonfler le mythe.
* **Simulateur de paramètres retraites** : effet sur la dépense en points de PIB d'un changement d'âge, d'indexation ou de durée.
* **RFC « règle de pilotage automatique »** comparant Suède, Pays-Bas et système français.

---

## Sources

* COR, rapport annuel 2026 : [synthèse](https://www.cor-retraites.fr/sites/default/files/2026-06/Synth%C3%A8se_RA_2026.pdf) et [rapport complet](https://www.cor-retraites.fr/sites/default/files/2026-07/RA_2026_def_0.pdf).
* COR, rapport annuel 2025 : [synthèse](https://www.cor-retraites.fr/sites/default/files/2025-06/Synth%C3%A8se_Def_.pdf).
* DREES, *La protection sociale en France et en Europe en 2024*, édition 2025 : [page de la publication](https://drees.solidarites-sante.gouv.fr/publications-communique-de-presse/panoramas-de-la-drees/251217-protection-sociale-france-europe-2024).
* DREES, comptes nationaux de la santé, [fiche « Les dépenses de gestion du système de santé »](https://www.drees.solidarites-sante.gouv.fr/sites/default/files/2025-09/CNS%20-%20Fiche%2024%20-%20Les%20d%C3%A9penses%20de%20gestion%20du%20syst%C3%A8me%20de%20sant%C3%A9.pdf) (les chiffres 2022 cités viennent de l'édition 2023 ; mettre à jour avec cette fiche).
