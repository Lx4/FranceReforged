# RFC-0001 : Remplacement des absences courtes géré par l'établissement

* **Statut :** Brouillon (première RFC, écrite pour éprouver le gabarit)
* **Domaine :** École
* **Horizon de test pilote :** 18 mois (une année scolaire complète + préparation)

---

## 1. Le problème actuel (Existant factuel)

Quand un professeur de collège ou de lycée est absent moins de quinze jours, ses élèves n'ont le plus souvent pas cours.

* **Heures perdues :** ~10 % des heures de cours du second degré non assurées en 2018-2019 (8,3 % au collège, 10,7 % en lycée général et technologique, 9,8 % en lycée professionnel), selon le rapport de la Cour des comptes de décembre 2021. Un rapport de décembre 2025 donnerait 7,5 % en 2024-2025 (vu seulement via la presse ; méthode peut-être différente).
* **Coût :** ~4 Md€ de masse salariale en 2017-2018 selon la Cour, dont ~1,5 Md€ de salaires versés pour des heures non remplacées.
* **Le cœur du problème est l'absence courte :** selon un rapport de l'Assemblée nationale, plus de 94 % des absences longues sont remplacées, contre moins de 12 % des absences courtes. Selon un rapport du Sénat, les absences non remplacées ont augmenté de 93,2 % entre 2018 et 2024.
* **Une part des absences est prévisible** (formation, jurys, réunions institutionnelles) : elles sont créées par l'institution elle-même.
* **Cause racine :** le remplacement long est géré par le rectorat avec des titulaires remplaçants ; le remplacement court repose sur le volontariat interne à l'établissement, sans budget à la main du chef d'établissement ni outil de mise en relation.

Sources (chiffres relevés dans des synthèses, à recouper dans les textes) :
[rapport d'information de l'Assemblée nationale n° 3198](https://www.assemblee-nationale.fr/dyn/docs/RINFANR5L17B3198.pdf) ·
[rapport du Sénat sur le remplacement des enseignants](https://www.senat.fr/fileadmin/cru-1750816532/Presse/Documents_pdf/Rapport_provisoire_ES_replct_enseignants.pdf) ·
[Acteurs publics sur le rapport de la Cour](https://acteurspublics.fr/articles/la-gestion-des-absences-des-enseignants-dans-le-viseur-de-la-cour-des-comptes/) ·
[Banque des Territoires, temps d'enseignement perdu au collège](https://www.banquedesterritoires.fr/au-college-le-temps-denseignement-perdu-est-source-diniquite-notamment-territoriale).
Le rapport primaire de la Cour des comptes (décembre 2021) reste à lier.

## 2. L'architecture cible

Chaque établissement dispose d'une **enveloppe annuelle de remplacement court** et de la liberté de l'employer.

* **Supprimé :**
  * La validation par le rectorat de chaque remplacement de moins de quinze jours.
  * Les convocations institutionnelles (formations, jurys) sur le temps de cours, sauf remplacement organisé par l'institution qui convoque.
* **Automatisé (code déterministe, pas d'IA décisionnelle) :**
  * Un outil qui, à la déclaration d'une absence, propose en quelques minutes les heures aux enseignants volontaires disponibles (même établissement, puis établissements voisins, puis vivier local agréé), et déclenche le paiement sans dossier.
  * Un tableau de bord public par établissement : heures dues, heures assurées.
* **Reste 100 % humain :**
  * Le choix du remplaçant par le chef d'établissement et l'équipe.
  * Le contenu pédagogique : un remplacement dans la discipline quand c'est possible, sinon une séance utile préparée à l'avance par l'équipe (pas de garderie).

**Financement (verrou 2) :** attention au piège comptable — les ~1,5 Md€ de salaires versés sans cours en face représentent une perte de *service rendu*, pas de la trésorerie libérable (le salaire d'un titulaire en arrêt maladie reste dû). Payer un remplaçant crée donc un **coût net supplémentaire**, qui doit être financé explicitement par : (1) la réduction à la source des absences évitables (formations et jurys déplacés hors temps de cours), et (2) le redéploiement de crédits existants déjà fléchés vers le remplacement court (type part remplacement du « pacte enseignant ») ou une réallocation budgétaire votée et transparente.

## 3. Inspirations et prototypes existants

* Le « pacte enseignant » de 2023 a créé des missions rémunérées de remplacement de courte durée ; son bilan (adhésion, heures réellement couvertes) est le premier élément à documenter, pour ne pas refaire la même chose.
* Pays où le chef d'établissement gère lui-même un budget et un vivier de remplaçants (Angleterre, Pays-Bas) : à documenter, y compris leurs dérives de coût avec les agences d'intérim.

## 4. Plan de migration et impact humain

* **Étape pilote :** deux académies volontaires aux profils opposés (une urbaine tendue, une rurale), tous les collèges, une année scolaire. Les établissements hors pilote servent de groupe de comparaison.
* **Impact sur les métiers :**
  * Enseignants : volontariat rémunéré, pas d'obligation nouvelle. Risque de pression implicite à traiter (voir section 5).
  * Chefs d'établissement : nouvelle responsabilité, donc temps et formation à prévoir.
  * Services de remplacement des rectorats : recentrés sur les absences longues ; pas de suppression de poste dans le pilote.
* **Mesure du succès :**
  1. Part des heures dues effectivement assurées (cible : diviser par deux les heures perdues pour absence courte).
  2. Part des remplacements assurés dans la discipline.
  3. Coût par heure assurée, comparé au groupe témoin.
* **Critère d'arrêt :** si, après une année, la part d'heures assurées ne s'améliore pas d'au moins un tiers par rapport au groupe témoin, le dispositif s'éteint (clause d'extinction intégrée).

## 5. Risques, angles morts et contre-arguments

* **« Il n'y a personne à appeler. »** Objection la plus solide : dans les disciplines et territoires en pénurie, une enveloppe ne crée pas de remplaçants. Le pilote doit mesurer séparément les zones tendues ; l'enveloppe doit pouvoir financer un vivier local (retraités récents, étudiants en master, professionnels agréés).
* **Inégalités entre établissements :** ceux qui attirent le moins sont ceux qui remplaceront le moins bien. Garde-fou : enveloppe modulée selon l'indice de position sociale et l'éloignement.
* **Charge et pression sur les enseignants :** le volontariat peut devenir une obligation de fait. Garde-fou : plafond d'heures par enseignant, suivi par les représentants du personnel.
* **Qualité :** une heure assurée hors discipline peut ne rien valoir. D'où la métrique 2.
* **Statut :** l'intervention de non-titulaires agréés touche aux obligations de service et au statut ; point à instruire avec les organisations syndicales avant le pilote, pas après.
* **Ce que la RFC ne règle pas :** la crise d'attractivité, qui est la cause profonde de la pénurie.
