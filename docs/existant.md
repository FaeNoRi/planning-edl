# Existant : plannEDL (référence fonctionnelle)

Relevé du 2026-12-15 sur `C:\laragon\www\plannEDL` (Laravel 10.42, Material Dashboard, Laravel Mix, jQuery/DataTables/Select2 en CDN). Chemins relatifs à ce dossier. Environ 2 700 lignes de PHP, l'essentiel dans `DataImportController`, `DataExportController` et `PreparationController` ; 22 vues Blade.

## Utilisateurs

Table `users` (19 comptes en local) : l'équipe administrative (`is_admin = 1`) et les intervenants ou formateurs (`is_admin = 0`). Un intervenant est relié à ses sessions par son nom (premier mot de `users.name` = `NomIntervenant`). Depuis la refonte, l'utilisateur (MDNI) est administrateur du projet.

## Inventaire fonctionnel (à porter)

| Module | Routes (plannEDL) | Ce que ça fait | Qui |
|---|---|---|---|
| Connexion | `sign-in`, `sign-out`, `verify`, `reset-password` | Connexion par e-mail, mot de passe oublié | tous |
| Dashboard / calendrier | `dashboard`, `get-events`, `filter-calendar`, `event-calendar` | FullCalendar : sessions Gescof, ajouts, préparations, absences ; filtres intervenant et code produit ; jours fériés (API gouv) ; fiche d'un événement | tous |
| Ajout au calendrier | `POST link-calendar` | Génère un fichier ICS de l'événement | tous |
| Ajouts manuels | `ajout/add`, `ajout/update`, `ajout/delete`, `ajout/{id}` | Sessions saisies à la main (table `ajout`) | admin (à confirmer) |
| Préparations | `preparation`, `preparation/*`, `calcul-preparation` | Créneaux de préparation (table `preparation`), calcul des heures planifiées par semaine face à `contract_hours`, export xlsx | admin (à confirmer) |
| Gestion des données | `data-management`, `import-gescof`, `import-absences`, `export-data` | Imports CSV par plage de dates, relevé Excel mensuel par intervenant | admin |
| Utilisateurs | `user-management`, `sign-up`, `user/edit/{id}`, `user/{user}`, `user/suppr/{user}` | Création, modification (rôle, heures de contrat), suppression | admin |
| Profil | `profile`, `user-profile`, `user-profile/` | Infos personnelles, couleur du thème ; heures de préparation de la semaine et des 3 suivantes | tous |
| Notifications | planificateur, `app:envoyer-notification-rappel` | Lundi 8 h : rappel des heures de préparation à **tous** les utilisateurs ; après import : vérification du planning envoyée à `User::find(1)` | — |

Pages non routées ou cassées (ne pas porter sans décision) : `pages/data/intervenant.blade.php` et `IntervenantController` (table `intervenant` vide), `import.blade.php`, `ajout/create.blade.php`, `/calcul-preparation` (appel sans argument), `WeeklyEmail` (`$user = 1`).

## Sécurité : constats du 2026-12-15 (premier passage, audit complet à faire)

À corriger **en priorité dans plannEDL** (code en production), décision du 2026-12-15 :

| Gravité | Constat | Où |
|---|---|---|
| Critique | Tout utilisateur connecté peut **créer un compte administrateur** : `sign-up` n'a que `auth`, et `is_admin` vient du formulaire | `routes/web.php`, `RegisterController::store` |
| Critique | Tout utilisateur connecté peut **modifier n'importe quel compte**, rôle compris | `PUT user/{user}`, `RegisterController::update` |
| Critique | **Suppression de compte en GET** : sans contrôle admin ni CSRF, un simple lien ou une image piégée suffit | `GET user/suppr/{user}`, `UserController::delete` |
| Haute | Imports (qui **suppriment** une plage de données), export, gestion des utilisateurs, ajouts et préparations : aucune vérification `is_admin` côté serveur, seulement le menu | `routes/web.php`, `sidebar.blade.php:36` |
| Haute | **XSS stockée possible** : la fiche d'événement est construite en HTML par concaténation, sans échappement de `LibelleStage`, `Observations`, `LieuSession`… (données Gescof), puis renvoyée avec `echo` | `DataImportController::eventCalendar` (`:235-324`) |
| Haute | Import sans transaction : un CSV invalide laisse la plage de dates vide | `DataImportController.php:91-93` |
| Moyenne | Fichiers ICS (`public/storage/ics`) et relevés Excel (`public/assets/exports`, noms d'intervenants dans le nom de fichier) **accessibles par URL sans connexion** | `DataImportController.php:339`, `DataExportController.php` |
| Moyenne | `link-calendar` génère l'ICS à partir de champs cachés du formulaire, que l'utilisateur peut modifier | `DataImportController::linkCalendar` |
| Moyenne | Mot de passe minimum 5 caractères à la création (8 à la réinitialisation) ; pas de limitation des tentatives de connexion à vérifier | `RegisterController.php:20`, `SessionsController.php` |
| Basse | `user/edit/{id}` sans `findOrFail` (erreur 500 sur un id inconnu) | `UserController::edit` |
| À vérifier | `APP_DEBUG` en production, en-têtes de sécurité, version de Laravel 10 (fin du support de sécurité en février 2025) | serveur, `composer.lock` |

## Performance : constats du 2026-12-15

- Le dashboard appelle `calendrier.api.gouv.fr` **en direct à chaque affichage** (`DataImportController.php:173`) : lenteur et panne si l'API ne répond pas. À mettre en cache (données annuelles).
- `::all()` sur des tables entières à chaque page (`import` : 3 777 lignes en local pour 2024 seulement, la production en a davantage) : `DataImportController::index`, `PreparationController`, `UserController::showProfile`.
- Jointures par nom avec `SUBSTRING_INDEX(name, ' ', 1)` : aucun index possible.
- `Schema::hasColumn` appelé dans la boucle de chargement des événements (`getFilteredEvents`).
- Dates en `varchar` : `whereBetween` fonctionne grâce au format `AAAA-MM-JJ`, mais sans index sur `DateSession` / `DateIndispo` / `NomIntervenant`. Index à ajouter (ajout compatible, Invariant 1).
- jQuery, Bootstrap, DataTables, Font Awesome chargés depuis des CDN ; CSS Material Dashboard complet.

## Dette et pièges connus

- 5 tables sans migration, `users` et `import` divergent des migrations (`docs/schema.md`).
- Routes `/` et `/dashboard` déclarées deux fois (la première gagne).
- `components/layout.blade.php:50` charge `assets/js/app.js`, qui n'existe pas.
- `vite.config.js` et `public/build/` orphelins (le build réel est Laravel Mix).
- Mois : « Aout » (`DataImportController.php:403`, nom des gabarits) et « Août » (`PreparationController.php:226`).
- Gabarits Excel présents pour 2024 seulement : aucun relevé possible pour 2025-2026 en local (`docs/import-export.md`).
- Planificateur `weeklyOn(1, '8:00')` : sur un cron OVH horaire à minute fixe, la tâche ne part que si le passage tombe exactement à 8 h 00 (fonctionnement réel en production à vérifier).
- `Observations` contient du HTML (`<br>`) stocké à l'import.
