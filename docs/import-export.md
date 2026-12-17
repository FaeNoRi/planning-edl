# Imports Gescof / absences et export Excel

Repris de `plannEDL/docs/import-export.md` le 2026-12-15 : décrit le **comportement de plannEDL** (chemins et numéros de ligne de l'ancien code), à reproduire dans planning-edl. Les données viennent toutes du logiciel **Gescof**, qui offre très peu de possibilités de mise en forme : le format CSV est une contrainte, pas un choix.

Points à corriger lors du portage (sans changer le résultat pour l'utilisateur) : transaction autour de suppression + import (Invariant 4), destinataire de la notification d'import (aujourd'hui `User::find(1)`), gabarits indépendants de l'année, exports hors de `public/`, orthographe du mois unifiée.

## Import Gescof (`POST import-gescof`)

- Code : `app/Http/Controllers/DataImportController.php:79-122`, `app/Imports/GescofImport.php`.
- Fichier : CSV, séparateur `;`, UTF-8, **sans ligne d'en-tête** ; colonnes lues par index 0 à 14.
- Date de session en colonne 2, format `d/m/Y`. Date vide → `2000-01-01`.
- Ligne ignorée si la colonne 0 contient « Thème de la séance ».
- Le formulaire demande une plage `start_date` / `end_date`.
- **Avant l'import, toutes les lignes de `import` dont `DateSession` est dans la plage sont supprimées** (`:91-93`), sans transaction : un CSV invalide laisse la plage vide. Les tables `ajout` et `preparation` ne sont pas touchées.
- Après l'import : notification `VerificationPlanningNotification` envoyée à `User::find(1)` (id en dur).

## Import absences (`POST import-absences`)

- Code : `DataImportController.php:124-142`, `app/Imports/AbsencesImport.php`. Même logique de remplacement par plage sur `absences`.

## Export Excel mensuel (`POST export-data`)

- Code : `app/Http/Controllers/DataExportController.php:26-282`.
- Gabarit : `public/assets/files/<MM>- <Mois> <AAAA>.xlsx`, nom construit à `:141` ; libellé du mois dans `DataImportController.php:393-410`.
- Gabarits présents : **2024 uniquement** (`01- Janvier 2024.xlsx` … `12- Décembre 2024.xlsx`). Orthographe exacte : « Février », « Aout » (sans accent), « Décembre ». `PreparationController.php:226` écrit « Août » : incohérence.
- Gabarit absent → exception, renvoi JSON 500 « Une erreur est survenue » (`:277-279`). Donc aucun export possible pour 2025 et 2026.
- Fichiers générés dans `public/assets/exports/` (accessibles par URL, noms contenant des noms d'intervenants).

## Analyse des gabarits (2026-12-17)

Comparaison des 12 gabarits 2024 de plannEDL (`public/assets/files/`), en lecture seule.

- **Structure commune** : feuille unique `A1:AM82`. Ligne 5 : nom (`D5`), heures au contrat (`AA5`), mois (`AH5`). Ligne 9 : numéros de semaine ; ligne 10 : Lu…Di ; ligne 11 : numéro du jour ; lignes 12 à 16 : heures normales, supplémentaires, absences, motif ; lignes 17 à 19 : contrôles. Lignes 21 à 55 : répartition des préparations par code (OP, POL-VILLE, FPC, CLSH, ES, GENERAL), total en colonne `AL`. Lignes 56 à 70 : totaux, dont absences par motif (`SUMIF` sur CP, RC, CHP, MAL, JF, CS, CE, CSS). Ligne 72 : remarques.
- **Ce qui change d'un mois à l'autre** : uniquement le mois (ligne 5), les numéros de semaine (ligne 9) et les jours (ligne 11). Janvier/février : 38 cellules différentes, toutes sur ces lignes, même fusion de cellules. Tout le reste (libellés, codes, formules, mise en page) est identique.
- **Seule variante de structure** : les mois sur **6 semaines** (septembre et décembre 2024) ont 7 colonnes de plus ; la colonne TOTAL et les formules sont décalées (178 fusions au lieu de 160).
- Conséquence : deux modèles suffisent, le reste se calcule (`docs/decisions.md` R4 et R7).

Défauts relevés, à confirmer par un test sur le jeu fictif avant correction :

- **Mois de 6 semaines** : `DataExportController.php` ne parcourt les colonnes de jours que jusqu'à `AM` (`while ($colDay != 'AM')`) ; les jours de la 6e semaine (ex. 30 septembre, 30-31 décembre 2024) ne seraient jamais remplis.
- **Rapprochement des codes par `str_contains`** sur la colonne A (lignes 23 à 55) : un code court peut remplir plusieurs lignes (« ES » est contenu dans ES-OP, ES-FPC, ES-CLSH, AN-ES), et un code sans ligne correspondante est perdu sans avertissement.
- **Motifs d'absence** : seuls « congés »/« congés payés » → CP et « repos »/« repos compensateur » → RC sont traduits ; tout autre motif est écrit tel quel et n'est compté par les `SUMIF` que s'il est exactement l'un des codes attendus.
- **Gabarits** : la ligne « BUS CONNECT'IN » (33) n'a pas de formule de total ; « FROMATION PROFESSIONNELLE CONTINUE » (ligne 35).

## Export préparation (`POST preparation/export`)

- `PreparationController.php` : export xlsx des préparations (maatwebsite/excel).
