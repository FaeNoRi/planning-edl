# Décisions et questions ouvertes

**Règle** : une recommandation n'est pas une décision. Ne rien coder qui en dépende sans le marquer comme hypothèse (`// HYPOTHÈSE R3 : …`) et le signaler. Quand une décision est prise : la déplacer dans « Décisions actées » avec la date et la source, et mettre à jour le Statut de `CLAUDE.md` et `docs/journal.md`.

## Décisions actées

| Date | N° | Décision | Source |
|---|---|---|---|
| 2026-12-15 | D1 | Refonte dans un **nouveau dossier `planning-edl`** ; `plannEDL` est gardé tel quel pour archive et sert de référence fonctionnelle | Utilisateur |
| 2026-12-15 | D2 | Retrait de **Material Dashboard** (thème Creative Tim ; appelé à tort « Tabler UI » au cadrage) | Utilisateur |
| 2026-12-15 | D3 | planning-edl et extranet-edl restent **deux projets séparés** : aucune fusion demandée par l'EDL. On aligne la pile et les conventions sur extranet-edl, ce qui garde la fusion possible sans rien coûter de plus | Utilisateur + recommandation |
| 2026-12-15 | D4 | Pile : **Laravel 13, PHP 8.4, Blade + Alpine + Tailwind v3, Vite**, Breeze, PHPUnit, Pint (comme extranet-edl) | Recommandation acceptée |
| 2026-12-15 | D5 | Base de données **compatible** : même schéma, ajouts seulement (index, tables, colonnes nullables). **La transition doit être irréprochable** : l'outil est indispensable au quotidien de l'EDL (Invariants 1 à 3 de `CLAUDE.md`) | Utilisateur |
| 2026-12-15 | D6 | Hébergement : **OVH mutualisé sans SSH, PHP 8.4** (passage en 8.5 possible). Cron réglé dans l'interface d'administration OVH | Utilisateur |
| 2026-12-15 | D7 | Périmètre : **modernisation de l'existant** d'abord. Les nouvelles fonctionnalités attendent que la nouvelle version soit stable | Utilisateur |
| 2026-12-15 | D8 | **Failles de sécurité corrigées au plus vite** dans l'application en production (plannEDL), sans attendre la refonte. Suivi dans `plannEDL\CLAUDE.md` | Utilisateur |
| 2026-12-15 | D9 | L'utilisateur (MDNI) devient **administrateur du projet** | Utilisateur |
| 2026-12-15 | D10 | Dev et tests sur un **jeu de données fictif** fidèle à l'architecture actuelle (identique en production) ; aucune donnée réelle. Les données viennent de **Gescof**, qui offre très peu de mise en forme : le format d'import est une contrainte | Utilisateur |

## Recommandations (à confirmer)

| N° | Sujet | Recommandation |
|---|---|---|
| R1 | Base de test | MySQL `planning_edl_test` reconstruite depuis le schéma de référence (`schema:dump`), `RefreshDatabase` autorisé sur cette base seulement. Pas de SQLite (requêtes et types MySQL). |
| R2 | Migrations | Migration « socle » fidèle à `docs/schema.md`, qui ne crée une table que si elle n'existe pas ; en production, la première livraison l'inscrit dans `migrations` sans rien recréer. Ensuite, migrations additives uniquement. |
| R3 | Lien utilisateur ↔ intervenant | Garder la jointure par nom au départ (isolée dans un scope) ; plus tard, colonne nullable ajoutée (ex. `users.nom_intervenant`) remplie par l'admin, sans toucher aux données importées. |
| R4 | Gabarits Excel | **Deux modèles fixes**, « 5 semaines » et « 6 semaines », indépendants du mois et de l'année : le code écrit le mois, l'année, les numéros de semaine et les jours (analyse du 2026-12-17, `docs/import-export.md` § Analyse des gabarits). Plus aucun gabarit à préparer chaque année. Résultat à valider sur les fichiers de référence (Invariant 5). |
| R7 | Relevé sans intervention | En plus de R4, **à valider par l'utilisateur** car le contenu du relevé change (Invariant 5) : jours fériés reportés en « JF » (calcul local, Pâques compris, sans API), week-ends et jours hors mois grisés ; contrôle avant génération (code produit sans ligne dans le relevé, motif d'absence inconnu, intervenant sans compte, semaine au-delà du contrat) ; génération groupée de tous les intervenants du mois (ZIP), éventuellement automatique le 1er du mois avec e-mail à l'administration ; correction des erreurs relevées dans l'existant. |
| R5 | Cron OVH | Reprendre le mécanisme d'extranet-edl : `cron.php` hors `public`, appelé toutes les heures, qui rattrape les tâches échues. |
| R6 | Bascule | Recette sur une copie de la base de production faite par l'utilisateur, puis bascule à un moment creux, avec l'ancienne version prête à être remise en place (même base, schéma compatible). |

## Questions ouvertes

1. **Domaine et emplacement** : l'adresse actuelle de plannEDL ? La nouvelle version la reprend-elle (remplacement des fichiers) ou passe-t-elle par un sous-domaine de recette avant bascule ?
2. **Cron OVH** : fréquence possible sur cette offre, script appelé aujourd'hui (`cron.php` ?) et version de PHP choisie dans la tâche. Le rappel du lundi 8 h part-il vraiment ?
3. **Gabarits Excel 2025-2026** : existent-ils en production ? Qui les fournit ? (Différences entre mois établies le 2026-12-17 : seules les lignes 5, 9 et 11 changent, voir R4.) Valider R7 avec la personne qui exploite les relevés : jours fériés, contrôles, génération groupée, corrections (ligne « BUS CONNECT'IN » sans total, « FROMATION »).
4. **Copie de la base de production** pour la recette (structure + données) : quand et comment (phpMyAdmin, par l'utilisateur) ? Et la table `migrations` est-elle vide en production aussi ?
5. **Droits des intervenants** : un intervenant (`is_admin = 0`) peut-il aujourd'hui créer des ajouts et des préparations, ou seulement consulter ? Que doit-il voir (tout le planning ou le sien) ?
6. **Format des CSV Gescof** : un export Gescof anonymisé (ou la liste exacte des colonnes et un exemple de ligne) pour construire le jeu fictif et les tests d'import.
7. **Intégration au dispositif d'agents** une fois Git et les tests en place ; ajout de planning-edl à `livraison-ftp.sh`.
