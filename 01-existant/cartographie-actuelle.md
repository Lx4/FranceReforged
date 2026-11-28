# 01 — L'Existant : cartographie factuelle et diagnostic des blocages

Avant de refactoriser un système, il faut cartographier ses grosses masses, ses flux financiers et sa dette technique réelle.

---

## 1. Les ordres de grandeur du modèle actuel

D'après les données consolidées de l'**INSEE**, de la **DGAFP** et de **Vie-publique.fr** :

* **Dépenses publiques totales :** plus de **1 600 milliards d'euros** (~57 % du PIB).
* **Emploi public total :** environ **5,85 millions d'agents** (près d'un emploi sur cinq), répartis en trois versants :
  * **Fonction publique d'État (FPE) :** ~2,58 millions d'agents (44 %, dont ~79 % dans les ministères et ~21 % dans les opérateurs nationaux / EPA).
  * **Fonction publique territoriale (FPT) :** ~2,02 millions d'agents (35 %, dont ~71 % dans les collectivités et ~29 % dans les établissements locaux / EPCI, en forte croissance).
  * **Fonction publique hospitalière (FPH) :** ~1,25 million d'agents (21 %, dont ~90 % dans les hôpitaux publics).

### Où va réellement l'argent ? (pour 1 000 € de dépenses publiques — INSEE / norme COFOG)

* **Protection sociale : ~415 €** (dont retraites ~234 €, maladie/invalidité ~50 €, famille ~40 €, chômage ~29 €, minima sociaux ~22 €, logement ~13 €).
* **Santé : ~156 €** (hôpitaux publics, soins de ville, cliniques).
* **Services généraux des administrations : ~108 €** (fonctionnement institutionnel global et intérêts de la dette ~35 €).
* **Affaires économiques : ~99 €** (aides aux entreprises, transports, énergie).
* **Enseignement : ~89 €**.
* **Défense : ~32 €**.
* **Ordre et sécurité publics (police, gendarmerie, justice, prisons) : ~31 €**.
* **Autres (culture/loisirs, logement/équipements collectifs, environnement) : ~69 €**.

> **Constats clés pour le refactoring :** le régalien strict (défense, sécurité, justice) ne pèse qu'environ **6,3 %** de la dépense publique totale, tandis que le bloc **protection sociale + santé** en représente près de **57 %**.

---

## 2. Le « millefeuille » territorial et administratif

Selon **Vie-publique.fr**, l'organisation territoriale empile aujourd'hui plusieurs strates sans lien hiérarchique entre elles (aucune collectivité n'a de tutelle sur une autre), auxquelles s'ajoutent les services déconcentrés de l'État (préfectures, rectorats, ARS) et des centaines d'opérateurs :

* **+35 000 communes** (seul niveau à conserver la clause générale de compétence : écoles primaires, urbanisme, état civil, police municipale, CCAS).
* **Les intercommunalités (EPCI)** (mutualisation : eau, déchets, transports urbains, urbanisme intercommunal).
* **101 départements** (action sociale : RSA, APA, handicap, enfance ; collèges ; voirie ; SDIS).
* **18 régions** (13 en métropole : économie, formation professionnelle, lycées, TER, aménagement).

Les conséquences documentées (notamment par les rapports **Ravignon** et **Woerth** en 2024) : dilution des responsabilités (« qui fait quoi ? »), financements croisés, lourdeur normative et surcoûts de coordination chiffrés en milliards d'euros — même si les défenseurs du maillage actuel soulignent l'attachement démocratique à la proximité de la mairie.

---

## 3. Les 4 dettes structurelles à traiter

### A. La dette d'exécution numérique (le syndrome du « Guichet unique »)
L'audit flash de la **Cour des comptes** (décembre 2023) et les travaux du **Sénat** sur le **Guichet unique des entreprises (INPI)** illustrent un schéma récurrent des grands projets IT de l'État :
* Imposition de calendriers politiques avant la maturité technique et absence de tests grandeur nature.
* Empilement de règles juridiques complexes jamais simplifiées avant d'être codées.
* Perte de maîtrise d'œuvre technique interne et dépendance à des méga-contrats externes auprès d'ESN.
* Systèmes d'information en silos entre ministères et opérateurs (également pointés par la Cour des comptes dans ses audits numériques).

### B. L'érosion de l'ingénierie et des « grands projets »
L'économiste **Élie Cohen** (*Le Colbertisme high-tech*) a montré comment l'alliance entre corps d'ingénieurs d'État, opérateurs publics et industriels (nucléaire, TGV, Ariane, Airbus) s'est fissurée à partir des années 1990-2000 au profit d'une gestion court-termiste, conduisant à une perte de compétences techniques critiques. Le **rapport Draghi (2024)** souligne en parallèle le retard européen en capital-risque, innovation de rupture et utilisation stratégique de la commande publique.

### C. Le paradoxe de la souveraineté et du « zéro risque »
Les analyses de l'**IFRI** et du **Sénat** mettent en évidence des contradictions majeures entre ambitions réglementaires et réalités matérielles :
* **Énergie :** interdiction du gaz de schiste sur le sol européen au nom du principe de précaution, suivie d'importations massives de GNL américain issu de la fracturation hydraulique après la rupture avec le gaz russe.
* **Spatial et Tech :** lenteur institutionnelle et régulation précoce avant l'émergence de champions locaux, menant à une dépendance aux lanceurs (SpaceX), puces, clouds et modèles d'IA extra-européens.

### D. La conformité normative au détriment de la qualité et du temps long (ex. construction)
Le **rapport Girometti-Leclercq (2021)** (via **Vie-publique.fr** et la **Banque des Territoires**) documente la dégradation de la qualité d'usage dans la construction neuve : malgré un empilement de normes techniques, la pression foncière et la recherche de rentabilité immédiate ont réduit les surfaces, généralisé la standardisation low-cost et affaibli la durabilité architecturale et esthétique du bâti.

---

## Sources de référence de cette section
* **INSEE** & **DGAFP** : comptes nationaux (COFOG) et rapport annuel sur l'état de la fonction publique.
* **Vie-publique.fr** : organisation territoriale et répartition des compétences.
* **Cour des comptes** & **Sénat** : audit flash sur le Guichet unique des entreprises (2023) et rapports sur les systèmes d'information publics.
* **IFRI** : travaux sur l'autonomie stratégique européenne (énergie, spatial).
* **Élie Cohen** (*Le Colbertisme high-tech*) et **Mario Draghi** (*The Future of European Competitiveness*, 2024).
* **Rapport Girometti-Leclercq** (*Référentiel du logement de qualité*, 2021).
