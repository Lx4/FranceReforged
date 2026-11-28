---
id: diag-it-public-et-normes
secteur: Numerique public, marches publics et construction
statut: v0.1
sources_principales: [Cour des comptes, Senat, OCDE, Rapport Girometti-Leclercq, Parlement britannique GDS]
artefacts_cibles: [autopsie-guichet-unique, comparatif-esn-vs-gds, rfc-construction-durable]
---

# Diagnostic d'exécution — IT public, marchés publics et normes (cas Construction)

## 1. Cas d'école 1 : Le Guichet unique des entreprises (INPI)

D'après l'audit flash de la **Cour des comptes** (décembre 2023) et les travaux du **Sénat**, le basculement obligatoire au 1er janvier 2023 a entraîné bugs majeurs, blocages d'immatriculations/Kbis et recours en urgence à des procédures de secours.

**Causes racines documentées :**
1. **Calendrier politique imposé avant la maturité technique** et absence de tests grandeur nature avant bascule forcée.
2. **Complexité juridique jamais nettoyée avant de coder :** tentative d'informatiser en bloc des règles éclatées entre INPI, greffes, INSEE, Urssaf et services fiscaux.
3. **Perte de maîtrise d'œuvre interne :** dépendance structurelle aux prestataires externes (ESN) et aux contrats en cascade, sans équipe produit/ingénierie souveraine aux commandes.

**Contre-modèle documenté (OCDE / Parlement britannique) :** le **GDS (*Government Digital Service*)** britannique et **GovTech Singapour** ont cassé ce cycle en internalisant des ingénieurs seniors, en interdisant les projets « tunnels » pluriannuels, en imposant des livraisons incrémentales et un droit de veto central sur les contrats IT absurdes.

---

## 2. Cas d'école 2 : La construction neuve et la « conformité sans qualité »

D'après le **rapport Girometti-Leclercq (2021)** (*Référentiel du logement de qualité*, relayé par **Vie-publique.fr** et la **Banque des Territoires**), la production immobilière des deux dernières décennies présente un paradoxe majeur :
* **Empilement de normes techniques** (thermiques, réglementaires, procédurales) censées garantir la qualité.
* **Régression réelle de la qualité d'usage et de durabilité :** réduction des surfaces moyennes, généralisation des logements mono-orientés, plafonds au minimum réglementaire, standardisation low-cost et ouvrages d'aménagement conçus pour le coût immédiat (ex. gabions/béton banalisé) plutôt que pour durer 150 ans.

**Cause racine :** des règles lourdes couplées à la cherté du foncier incitent les promoteurs à optimiser la marge immédiate en cochant le minimum légal, au détriment des volumes, de la lumière, de l'esthétique et de la tenue patrimoniale.

---

## 3. Leviers concrets de refactoring (pistes pour RFC)

* **IT public :** fin des méga-contrats ESN en maîtrise d'œuvre aveugle ; création d'une équipe tech interne payée au marché ; interdiction de basculer sans test pilote réel ; simplification de la loi avant le code (*Rules as Code*).
* **Construction :** dérégulation procédurale (alléger les lourdeurs qui freinent l'offre et renchérissent le m²), couplée à une incitation forte au **long terme patrimonial** (qualité d'usage, matériaux durables locaux comme la pierre massive découpée numériquement et le bois d'ingénierie, liberté architecturale encadrée par la durabilité plutôt que la micro-norme).

---

## 4. Idées d'artefacts à générer depuis cette fiche

* **Post-mortem visuel « Anatomie d'un fiasco IT public »** (Guichet unique INPI vs méthode GDS/GovTech).
* **Comparatif « Logement normé court-termiste vs Bâti durable 150 ans »** (coût complet sur 50 ans, surfaces, matériaux, esthétique).
