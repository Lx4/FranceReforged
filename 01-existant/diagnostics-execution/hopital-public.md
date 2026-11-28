---
id: diag-hopital-public
secteur: Hopital public et sante
statut: v0.1
sources_principales: [OCDE, Cour des comptes, DREES, INSEE, Vie-publique.fr]
artefacts_cibles: [infographie-admin-vs-soignants, audit-temps-soignant, rfc-si-hospitalier-ia]
---

# Diagnostic d'exécution — Hôpital public

## 1. Données clés vérifiées

* **Effectifs hospitaliers publics (INSEE / DGAFP) :** ~**1,25 million d'agents** dans la fonction publique hospitalière (dont ~90 % en milieu hospitalier strict).
* **Part brute des non-soignants (OCDE) :** ~**34 %** en France contre **21 % à 25 %** en Allemagne.
* **Part corrigée et administratifs stricts (Cour des comptes / DREES / INSEE) :**
  * Le personnel **strictement administratif** (admissions, secrétaires médicales, RH, finances) représente environ **14 %** des effectifs hospitaliers français.
  * Une fois corrigé le biais d'externalisation (l'Allemagne sous-traite au privé la restauration, le bionettoyage, la blanchisserie et la maintenance que la France garde souvent en salariés publics), l'écart de personnel non soignant comparable entre les deux pays se resserre autour de **~20 %**.

---

## 2. Mythe vs Réalité

* **Le cliché fréquent :** « Il suffit de virer la moitié des administratifs à l'hôpital pour régler la crise, l'Allemagne en a beaucoup moins. »
* **La réalité documentée :** le chiffre brut de 34 % inclut des métiers techniques et logistiques externalisés ailleurs. Supprimer brutalement les secrétaires médicales sans changer les processus aggraverait même la charge des soignants. **Le vrai bug d'exécution**, c'est la **bureaucratisation du travail des soignants eux-mêmes** et le cloisonnement des systèmes d'information.

---

## 3. Les 3 causes racines d'exécution

1. **Charge bureaucratique transférée sur les soignants :** complexité de la tarification à l'activité (T2A), empilement de normes de contrôle et de traçabilité, et reporting permanent qui consomment une part croissante du temps médical et infirmier.
2. **Systèmes d'information hospitaliers cloisonnés :** mauvaise interopérabilité entre services, entre ville et hôpital, et entre établissements, entraînant des ressaisies multiples et des pertes de temps critiques (pointé par la Cour des comptes).
3. **Empilement de gouvernance et déficits chroniques :** articulation lourde entre ministère, ARS, directions hospitalières et pôles médicaux, dans un contexte de forte tension sur l'attractivité et la fidélisation des infirmiers et médecins.

---

## 4. Leviers concrets de refactoring (pistes pour RFC)

* **Copilotes IA médicaux et administratifs souverains :** transcription automatique des comptes rendus, pré-codage administratif, synthèse de dossier patient et interopérabilité native (socle *Once-Only* ville-hôpital) pour rendre du temps clinique pur aux soignants.
* **Simplification de la gouvernance territoriale de santé :** suppression des couches intermédiaires redondantes au profit d'un pilotage lisible au niveau de la Grande Région / bassin de soins et d'une autonomie accrue des équipes médicales dans les établissements.
* **Évaluation transparente des fonctions support :** distinguer clairement ce qui soulage réellement le soignant de ce qui relève du pur contrôle bureaucratique interne.

---

## 5. Idées d'artefacts à générer depuis cette fiche

* **Visualisation « Déconstruire le mythe des 34 % »** (décomposition soignants / technique-logistique / administratif strict France vs Allemagne).
* **Chronogramme d'une journée d'infirmier ou de médecin** : part de soin réel vs saisie/reporting avant et après IA.
