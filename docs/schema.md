# Schéma de la base `plannedl`

Repris de `plannEDL/docs/schema.md` le 2026-12-15. Ce schéma est **identique en production** (confirmé par l'utilisateur le 2026-12-15) et fait référence pour planning-edl : modèles, seeders du jeu fictif et base de test le reproduisent exactement (Invariants 1 et 2 de `CLAUDE.md`).

Relevé du 2026-12-09 sur la base locale (`SHOW COLUMNS`). La table `migrations` est **vide** : aucune migration n'a jamais été enregistrée, alors que toutes les tables existent.

## Tables sans migration (le schéma n'existe que dans la base)

Toutes les dates et heures sont stockées en `varchar`, pas en `date`/`time`.

| Table | Modèle | Lignes | Colonnes |
|---|---|---|---|
| `absences` | `Absences` | 88 | id int, NomIntervenant, PrenomIntervenant, DateIndispo varchar(12), HeureDebut, HeureFin varchar(12), NbHeures varchar(6), Motif varchar(50), timestamps |
| `ajout` | `DataAjout` | 0 | id bigint, NomIntervenant, PrenomIntervenant, CodeProduit varchar(15), DateSession varchar(12), HeureDebut varchar(6), HeureFin, LibelleStage, LieuSession, NbParticipant varchar(8), Observations varchar(1000) — pas de timestamps |
| `codes` | `CodeProduit` | 80 | ID int (majuscules), CodeProduit varchar(50), TypeCode varchar(50) |
| `intervenant` | `Intervenant` | 0 | id int, NomIntervenant, PrenomIntervenant varchar(100) |
| `preparation` | `Preparation` | 24 | id int, NomIntervenant, PrenomIntervenant, CodeProduit varchar(15), DateSession varchar(12), HeureDebut, HeureFin varchar(12), LibellePrep — pas de timestamps |

## Tables avec migration, mais divergentes

- `users` (19 lignes) : la migration ne crée pas `is_admin` tinyint(1) NOT NULL, `contract_hours` int NOT NULL, `phone`, `location`, `about`, `theme_color` varchar(10). Ces colonnes existent en base.
- `import` (3 777 lignes, données Gescof) : la migration `2023_12_01_000000` déclare `RaisonSociale` NOT NULL, **absente de la base et du modèle**. En base : id, NomIntervenant, PrenomIntervenant, DateSession varchar(12), NumSession varchar(8), Salle, HeureDebut, HeureFin, CodeProduit varchar(15), Etat varchar(15), LibelleStage, LieuSession, NbParticipant varchar(8), Module, Observations varchar(1000), DateCar varchar(12), timestamps.
- `failed_jobs`, `jobs` (4 lignes), `notifications` (19), `password_reset_tokens`, `personal_access_tokens` : conformes aux migrations Laravel standard.

## Formats des valeurs (écrits par plannEDL, à conserver)

| Champ | Format | Source |
|---|---|---|
| `DateSession`, `DateIndispo` | `AAAA-MM-JJ` (converti depuis `JJ/MM/AAAA` du CSV) ; `2000-01-01` si date Gescof vide | `GescofImport.php`, `AbsencesImport.php` |
| `HeureDebut`, `HeureFin` | `HH:MM`, tel que fourni par Gescof ; absences : `23:59` réécrit en `00:00` | idem |
| `Observations` (`import`) | texte Gescof où `_x000d_` est remplacé par `<br>` : **du HTML est stocké** | `GescofImport.php` |
| `LieuSession` | « L école » corrigé en « École » à l'import | `GescofImport.php` |
| `NbParticipant`, `NumSession`, `NbHeures` | chaînes, pas d'entiers | — |
| `users.name` | « NOM Prénom » : le premier mot sert de clé de jointure avec `NomIntervenant` | `DataImportController.php` (`SUBSTRING_INDEX`) |
| `users.is_admin` | 0 = Formateur (intervenant), 1 = Administrateur | `user-edit.blade.php` |
| `users.contract_hours` | heures de préparation au contrat, reportées dans le relevé Excel (cellule AA5) | `DataExportController.php`, `PreparationController.php` |
| `users.theme_color` | couleur du thème Material Dashboard | `auth.blade.php` (abandonnée par la refonte, colonne conservée) |

À vérifier sur le code de plannEDL avant de figer les casts : format exact des dates et heures saisies par les formulaires `ajout` et `preparation`.

## Conséquences

- `php artisan migrate` tenterait de recréer `users` et échouerait (tables existantes, `migrations` vide). Ne pas le lancer sans décision.
- Une base neuve créée par les migrations seules serait inutilisable (5 tables absentes, colonnes `users` manquantes, `RaisonSociale` en trop).
- Pour planning-edl (recommandation, `docs/decisions.md`) : une migration « socle » fidèle à ce relevé, qui ne crée une table que si elle n'existe pas, puis les migrations additives. La table `migrations` est vide en local (à vérifier en production) : la première livraison devra y inscrire les migrations socle sans rien recréer.
