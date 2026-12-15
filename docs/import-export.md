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

## Export préparation (`POST preparation/export`)

- `PreparationController.php` : export xlsx des préparations (maatwebsite/excel).
