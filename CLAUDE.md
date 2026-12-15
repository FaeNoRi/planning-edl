# planning-edl

Planning des intervenants de l'**École des Langues Grand Calais** (EDL) : imports Gescof, absences, préparations, ajouts manuels, calendrier, relevé Excel mensuel. Utilisé au quotidien par l'équipe administrative et les intervenants de l'EDL.

**Refonte complète de plannEDL** (`C:\laragon\www\plannEDL`, Laravel 10 + Material Dashboard, en production). L'ancien dossier est **archivé tel quel** : il sert de référence fonctionnelle et ne reçoit que les correctifs de sécurité urgents (voir Statut). Le nouveau projet reprend **la même base de données** (schéma compatible, voir Invariants) : la bascule doit être transparente pour les utilisateurs et réversible à tout moment.

## Statut (5 lignes au plus ; le détail daté va dans `docs/journal.md`)

- **Cadrage terminé le 2026-12-15** (`docs/decisions.md`). Aucun code : le dossier ne contient que la documentation.
- **Priorité (phase 0)** : correctifs de sécurité urgents dans **plannEDL** (code en production), voir `docs/existant.md` § Sécurité. Exception assumée à l'archivage : sauvegarde `_backups\<date>\` avant chaque fichier modifié.
- **Ensuite** : phase 1 (Git, squelette Laravel 13, base de dev + base de test, jeu de données fictif), puis portage module par module (`docs/plan.md`).
- **Ouvert** : questions de `docs/decisions.md` § Questions ouvertes (domaine, cron OVH, gabarits Excel).

## Pile cible (décidée le 2026-12-15)

Alignée sur extranet-edl (`C:\laragon\www\extranet-edl\CLAUDE.md`) pour partager les conventions, sans engagement de fusion :
- **Laravel 13**, **PHP 8.4** (OVH mutualisé en 8.4, passage en 8.5 possible).
- Front **Blade + Alpine + Tailwind CSS v3**, build **Vite** (`public/build`), Laravel Breeze. **Plus de Material Dashboard**, ni jQuery, ni CDN.
- FullCalendar 6 installé par npm et compilé par Vite.
- maatwebsite/excel + PhpSpreadsheet pour le relevé mensuel (gabarits xlsx).
- PHPUnit (attributs, pas d'annotations), Laravel Pint (preset `laravel`).
- E-mails : Brevo (comme plannEDL).

## Commandes (à confirmer à la création du squelette)

PHP du PATH = 8.2, insuffisant. PHP 8.4 : `C:\laragon\bin\php\php-8.4.7-nts-Win32-vs17-x64\php.exe` (noté `PHP84`). MySQL : démarrer Laragon (« Démarrer tout »), jamais `mysqld` à la main.

```powershell
cd C:\laragon\www\planning-edl
PHP84 artisan test        # base MySQL planning_edl_test (voir Tests)
PHP84 vendor/bin/pint
npm run build             # après tout ajout de classes Tailwind
PHP84 artisan serve --port=8124
```

⚠ **Création du squelette** : `composer create-project` et `laravel new` exigent un dossier vide. Créer le squelette dans un dossier temporaire, puis y déplacer `CLAUDE.md` et `docs/` (ou l'inverse), avant `git init`.

## Bases de données

- **Production** : base MySQL OVH de plannEDL, partagée par l'ancienne et la nouvelle application pendant la transition.
- **Dev locale** : `planning_edl` = structure de `plannedl` (`mysqldump --no-data`) + **jeu de données fictif** généré (décision 2026-12-15 : aucune donnée réelle). La base locale `plannedl` (données 2024) n'est jamais modifiée.
- **Tests** : `planning_edl_test`, MySQL (le schéma et certaines requêtes sont propres à MySQL). Le schéma y est reconstruit depuis le schéma de référence (`docs/schema.md`, puis `database/schema/mysql-schema.sql` une fois le squelette créé). Pas de SQLite.
- `RefreshDatabase` et `migrate:fresh` sont **autorisés uniquement** sur `planning_edl` et `planning_edl_test`. Jamais sur `plannedl` ni sur la production.

## Invariants non négociables

1. **Schéma compatible** : aucune table ni colonne existante renommée, supprimée ou changée de type ou de format. Seuls ajouts permis : index, nouvelles tables, colonnes **nullables** ou avec défaut. À tout moment, **plannEDL doit pouvoir tourner sans modification** sur la base modifiée (retour arrière immédiat).
2. **Formats de données identiques** : les dates et heures restent des `varchar` au format écrit par plannEDL (`docs/schema.md`). Les casts et mutateurs Eloquent relisent et réécrivent exactement ce format ; aucune donnée existante n'est réécrite en masse.
3. **Mots de passe** : hash bcrypt conservés tels quels ; aucun utilisateur ne doit réinitialiser son mot de passe à la bascule.
4. **Import Gescof et absences** : la suppression de la plage de dates et la réimportation se font **dans une transaction** ; un fichier invalide ne vide jamais une plage. Ne jamais élargir la suppression au-delà de la plage choisie, ni aux tables `ajout` et `preparation`.
5. **Relevé Excel** : à données égales, le fichier produit est identique à celui de plannEDL (cellules, formules, mise en page), sauf écart validé par l'utilisateur. Vérifié par des fichiers de référence (`docs/plan.md`, phase 1).
6. **Droits côté serveur** : toute route d'administration (utilisateurs, imports, exports, codes) vérifie le rôle admin par middleware ou Policy, jamais seulement dans la vue. Pas d'inscription publique.
7. **Toute modification de schéma** passe par une migration, et est livrée en production sous forme de SQL à appliquer par l'utilisateur, après sauvegarde de la base.
8. Aucune donnée réelle (export Gescof, base de production) dans le dépôt ni dans les tests.

## Conventions

- Français pour l'interface, la documentation, les commentaires et les messages de commit (comme extranet-edl).
- Modèles Eloquent sur les tables existantes : `$table` explicite (`import`, `ajout`, `preparation`, `absences`, `codes`, `intervenant`), clé `ID` pour `codes`, `$timestamps = false` pour `ajout`, `preparation`, `codes`, `intervenant`. Colonnes en PascalCase conservées.
- Lien utilisateur ↔ intervenant : aujourd'hui par le nom (`SUBSTRING_INDEX(users.name, ' ', 1)` = `NomIntervenant`). À isoler dans un seul endroit (scope ou service) ; toute amélioration passe par une colonne ajoutée, jamais par un changement des données existantes.
- Pas de N+1 : `Model::preventLazyLoading()` hors production.
- CSP stricte comme extranet-edl : pas de `<script>` ni de gestionnaire en ligne dans les vues, Alpine à la place ; pas de HTML construit par concaténation dans les contrôleurs.
- Fichiers générés (ICS, exports Excel) servis par une route authentifiée, jamais écrits dans `public/`.
- `env()` seulement dans `config/`.

## Déploiement

- OVH mutualisé, **sans SSH**, PHP 8.4. Envoi FTP fait par l'utilisateur ; aucune action de Claude sur le serveur.
- Cron géré depuis l'interface OVH (fonctionnement à documenter, voir `docs/decisions.md`). Sur mutualisé, le cron OVH tourne au mieux toutes les heures à minute fixe : reprendre le mécanisme de rattrapage d'extranet-edl (`cron.php` hors `public` → commande qui exécute les tâches échues, voir `C:\laragon\www\extranet-edl\docs\exploitation.md`).
- Livraisons : à ajouter à `livraison-ftp.sh` quand le projet sera sous Git (à décider).
- Bascule : procédure dans `docs/plan.md`, phase 6. Pas de `migrate:rollback` en production : restaurer la sauvegarde.

## Agents

Le projet n'est **pas encore dans le dispositif d'agents** : travail direct par CLAUDE MAIN. Intégration envisagée dès que Git, `planning_edl_test` et la suite de tests sont en place (ajout au routage de `~/.claude/CLAUDE.md` à valider par l'utilisateur).

## Où trouver l'information (lire à la demande)

| Fichier | Contenu | Quand le lire |
|---|---|---|
| `docs/decisions.md` | Décisions actées (datées) et questions ouvertes | Avant toute décision technique ou fonctionnelle |
| `docs/plan.md` | Plan de refonte en phases, critères de bascule | Pour savoir quoi faire ensuite |
| `docs/existant.md` | Inventaire fonctionnel de plannEDL, failles et problèmes de performance relevés, code cassé | Avant de porter un module ou de corriger plannEDL |
| `docs/schema.md` | Schéma réel de la base (identique en production) | Avant tout modèle, requête, migration, seeder ou test |
| `docs/import-export.md` | Format CSV Gescof, import absences, gabarits et relevé Excel | Avant de toucher aux imports, exports ou gabarits |
| `docs/journal.md` | Historique daté | Pour savoir ce qui a été fait et quand |
| `C:\laragon\www\plannEDL\` | Code de l'ancienne application (archive, référence fonctionnelle) | Pour vérifier un comportement existant |
| `C:\laragon\www\extranet-edl\CLAUDE.md` | Conventions de la pile commune | Avant de créer le squelette ou un composant |
