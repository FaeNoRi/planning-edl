# Plan de refonte

Établi le 2026-12-15. Chaque phase se termine par une vérification ; on ne passe pas à la suivante sans elle. Ordre des modules choisi pour livrer d'abord ce qui protège les données.

## Phase 0 : correctifs de sécurité urgents dans plannEDL (priorité, D8)

Dans `C:\laragon\www\plannEDL`, sans Git : sauvegarde `_backups\<date>\` avant chaque fichier, puis liste des fichiers modifiés pour la livraison FTP.
- Middleware admin sur `sign-up`, `user/*`, `user-management`, imports, export (et ajouts/préparations selon la question ouverte 5).
- `is_admin` et `contract_hours` acceptés seulement d'un admin ; suppression de compte en `DELETE` avec CSRF.
- Fiche d'événement : échappement des champs (garder les `<br>` d'`Observations`).
- Transaction autour de la suppression de plage + import.
- Vérification manuelle sur `plannedl.test` (comptes admin et non admin). Pas de `php artisan test` (il tourne sur la vraie base).

Livrable : liste de fichiers + LISEZMOI pour l'envoi FTP par l'utilisateur.

## Phase 1 : socle de planning-edl

1. Squelette Laravel 13 (dossier temporaire, puis déplacement, voir `CLAUDE.md`), `git init`, premier commit.
2. Breeze Blade, Tailwind v3, Vite, Pint, PHPUnit ; CSP et en-têtes de sécurité repris d'extranet-edl.
3. Bases `planning_edl` (dev) et `planning_edl_test` créées depuis la structure de `plannedl` ; migration socle (R2) ; `schema:dump`.
4. Modèles sur les tables existantes (casts au format exact, `docs/schema.md`).
5. **Jeu de données fictif** (D10) : seeder qui produit intervenants, sessions Gescof, ajouts, préparations, absences, codes produits, comptes admin et intervenant, sur plusieurs mois et années ; plus un CSV Gescof et un CSV d'absences fictifs au format réel pour les tests d'import.
6. **Fichiers de référence** : relevés Excel produits par plannEDL sur le jeu fictif (base `plannedl` jamais touchée : copie locale dédiée), pour comparer l'export de planning-edl cellule par cellule.

## Phase 2 : audit complet

Rapport écrit (`docs/audit.md`) : sécurité (OWASP, authentification, droits, fichiers, en-têtes, dépendances), performance (requêtes, index, cache), exploitation (cron, sauvegardes, `APP_DEBUG`). Complète `docs/existant.md` et alimente les phases suivantes.

## Phase 3 : portage module par module (tests à chaque étape)

1. Connexion, mot de passe oublié, rôles (Policies, middleware), gestion des utilisateurs. Connexion vérifiée avec un hash bcrypt de plannEDL.
2. Imports Gescof et absences (transaction, validation du fichier, aperçu du nombre de lignes avant remplacement).
3. Calendrier (FullCalendar 6 par Vite, filtres, fiche d'événement en Blade échappé, jours fériés en cache, ICS servi par route).
4. Ajouts manuels et préparations, calcul des heures de préparation.
5. Relevé Excel mensuel et export des préparations, comparés aux fichiers de référence.
6. Profil, notifications (Brevo), planificateur et `cron.php`.

## Phase 4 : interface

Maquettes validées par l'utilisateur avant intégration ; charte EDL (classes `edl-*` d'extranet-edl), responsive, accessibilité (un seul `h1`, contrastes).

## Phase 5 : performance

Index ajoutés (`DateSession`, `DateIndispo`, `NomIntervenant`), requêtes bornées à la période affichée, pagination côté serveur, cache des jours fériés ; mesure avant et après sur le jeu fictif.

## Phase 6 : recette et bascule

1. Copie de la base de production (faite par l'utilisateur) chargée en local : planning-edl et plannEDL tournent dessus ; parcours complet et comparaison des relevés Excel.
2. Contrôle que plannEDL fonctionne toujours sur le schéma modifié (Invariant 1).
3. Recette par l'équipe EDL sur un site de test protégé.
4. Bascule à un moment creux : sauvegarde de la base, SQL des migrations additives, envoi FTP, cron mis à jour, vérifications.
5. Retour arrière documenté : remettre les fichiers de plannEDL (la base reste compatible).
