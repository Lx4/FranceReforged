---
id: diag-education-nationale
secteur: Education nationale
statut: v0.1
sources_principales: [DEPP, Cour des comptes, OCDE, Assemblee nationale, Vie-publique.fr]
artefacts_cibles: [infographie-effectifs, comparateur-budget-pensions, rfc-autonomie-etablissements]
---

# Diagnostic d'exécution — Éducation nationale

## 1. Données clés vérifiées

* **Effectifs totaux (DEPP) :** ~**1,2 million d'agents** (enseignement scolaire et supérieur).
  * **~850 000 enseignants** (public + privé sous contrat), soit ~70 % des effectifs.
  * **~350 000 non-enseignants**, dont **>130 000 AESH** (accompagnants d'élèves en situation de handicap, soit >10 % du total, souvent en temps partiel subi autour de 63 % de quotité), plus la vie scolaire (CPE, surveillants), le médico-social et les personnels administratifs (centrale, rectorats, DSDEN).
* **Budget :** plus de **60 milliards d'euros** pour le budget de l'enseignement scolaire (et près de 200 Md€ de dépense totale d'éducation tous acteurs/niveaux confondus).
* **Heures de cours perdues (Cour des comptes / Assemblée nationale) :** environ **9 % à 10 %** des heures obligatoires ne sont pas assurées au collège, majoritairement sur les absences de courte durée (< 15 jours).
  * *Précision v0.2 :* le rapport de la Cour des comptes de décembre 2021 donne, pour 2018-2019, ~10 % d'heures non assurées dans le second degré, dont **8,3 % au collège**, 10,7 % en lycée général et technologique et 9,8 % en lycée professionnel, pour un coût d'environ 4 Md€ de masse salariale. Un rapport de décembre 2025 (vu seulement via la presse) donnerait 7,5 % en 2024-2025. Le « 9–10 % au collège » ci-dessus est donc à recouper avec la source primaire. Détail et liens dans [RFC-0001](../../rfcs/0001-remplacement-court-etablissement.md).
* **Trajectoire de résultats (OCDE — PISA) :** baisse prononcée en mathématiques et en compréhension de l'écrit malgré la baisse démographique du nombre d'élèves, avec l'un des plus forts poids de l'origine sociale sur la réussite dans l'OCDE.

---

## 2. Mythe vs Réalité

* **Le cliché fréquent :** « L'argent disparaît parce qu'il y a plus de bureaucrates en rectorat que de profs. »
* **La réalité documentée :** la grande majorité des agents sont devant élèves (~70 %), et la hausse récente des non-enseignants vient surtout de l'explosion des **AESH**. Le problème est plus profond : une comptabilité faussée par les pensions, une crise de recrutement, des heures non remplacées et une gestion RH centralisée incapable d'allouer finement les moyens.

---

## 3. Les 4 causes racines d'exécution

1. **L'illusion comptable des pensions :** une part majeure des hausses apparentes du budget de l'Éducation finance les cotisations employeur pour les **retraites des anciens fonctionnaires d'État**, et non l'amélioration directe des classes ou des salaires nets des actifs.
2. **Crise d'attractivité et baisse de sélectivité :** rémunérations de début de carrière inférieures à la moyenne OCDE pour un bac+5 → concours (Capes, CRPE, notamment en maths et au primaire) qui ne font plus le plein → abaissement des barres d'admission ou recours massif aux contractuels.
3. **Incapacité à assurer la continuité pédagogique :** l'organisation rigide du remplacement laisse 9 à 10 % d'heures sans prof au collège, pénalisant en premier les établissements les plus fragiles.
4. **Rigidité RH et mauvaise allocation par niveau :** gestion hyper-centralisée des affectations, sous-consommation de crédits de formation continue (Cour des comptes), et dépense historiquement concentrée sur le lycée plutôt que sur le primaire où se fixent les fondamentaux. S'y ajoutent des facteurs sociétaux relevés par l'OCDE (distraction liée aux écrans, climat scolaire).

---

## 4. Leviers concrets de refactoring (pistes pour RFC)

* **Séparer comptablement les pensions passées du budget opérationnel réel par élève** pour rendre la dépense lisible.
* **Autonomie de gestion et de remplacement au niveau de l'établissement** (budget dédié au remplacement court, capacité à recruter et rémunérer des matières en tension comme les mathématiques).
* **Réallocation vers le primaire et les salaires d'entrée** gagée sur l'ajustement démographique des postes et l'automatisation des tâches administratives des directeurs/rectorats par l'IA.
* **Réintroduction d'une forte exigence de sélectivité et de fondamentaux** (lecture, mathématiques, sciences) avec transparence publique des résultats par établissement.

---

## 5. Idées d'artefacts à générer depuis cette fiche

* **Graphique « Où va vraiment 1 € de budget Éducation »** (salaires actifs vs pensions vs fonctionnement vs AESH).
* **Schéma de la chaîne d'un remplacement court** (processus bureaucratique actuel vs autonomie établissement).
* **RFC-Éducation** comparant autonomie des établissements / libre choix vs mixité sociale.
