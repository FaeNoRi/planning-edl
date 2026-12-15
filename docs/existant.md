# Existant : ce qu'il faut reconstruire

Ce document dit **ce que planning-edl doit faire et respecter**, d'après l'application actuelle, plannEDL (`C:\laragon\www\plannEDL`, relevé du 2026-12-15). Il ne suit pas l'état de plannEDL : ses bugs, ses correctifs et ses livraisons sont dans son propre référent (`plannEDL\CLAUDE.md`).

Comportement de référence : plannEDL **avec ses correctifs de sécurité du 2026-12-15** (droits vérifiés côté serveur). Pour vérifier un comportement précis, lire son code.

## Utilisateurs et rôles

Table `users` : l'équipe administrative (`is_admin = 1`) et les intervenants ou formateurs (`is_admin = 0`). Un formateur est relié à ses sessions par son nom (voir Contraintes héritées). L'utilisateur (MDNI) est administrateur du projet depuis la refonte.

## Fonctions à reconstruire

| Module | Ce que ça fait | Qui |
|---|---|---|
| Connexion | Connexion par e-mail et mot de passe, mot de passe oublié par e-mail | tous |
| Calendrier (accueil) | Sessions Gescof, ajouts manuels, préparations et absences sur un même calendrier ; filtres par intervenant et par code produit ; jours fériés ; fiche détaillée d'un événement | tous |
| Ajout à mon agenda | Fichier ICS d'un événement, depuis sa fiche | tous |
| Ajouts manuels | Sessions saisies à la main, hors Gescof (table `ajout`), jamais touchées par un import | admin |
| Préparations | Créneaux de préparation (table `preparation`) : page de gestion et export xlsx pour l'admin ; ajout, modification et suppression de **ses propres** préparations depuis le profil pour un formateur | admin, formateur (les siennes) |
| Calcul des heures de préparation | Heures planifiées par semaine face aux heures du contrat (`users.contract_hours`), sur la semaine en cours et les 3 suivantes, affichées dans le profil | formateur |
| Imports | Import CSV Gescof et import CSV des absences, chacun sur une plage de dates choisie (`docs/import-export.md`) | admin |
| Relevé Excel mensuel | Relevé d'un intervenant pour un mois, rempli dans un gabarit xlsx (`docs/import-export.md`) | admin |
| Utilisateurs | Création, modification (rôle, heures de contrat), suppression | admin |
| Profil | Coordonnées (nom, e-mail, téléphone, lieu, présentation) | tous |
| Notifications | Rappel hebdomadaire des heures de préparation (lundi 8 h) ; message « vérifier le planning » après un import Gescof | — |

Non repris sans décision : la page intervenants (table `intervenant` vide), le choix de couleur du thème (lié à Material Dashboard ; la colonne `theme_color` reste en base).

## Contraintes héritées

Elles viennent de la base partagée et des fichiers Gescof : la nouvelle version doit faire avec.
- **Schéma** : 5 tables sans migration, `users` et `import` différents de leurs migrations (`docs/schema.md`).
- **Dates et heures en texte** (`varchar`), format `AAAA-MM-JJ` et `HH:MM`. Les comparaisons de dates marchent grâce à ce format : ne jamais l'altérer.
- **`Observations` contient des `<br>`** stockés à l'import : à afficher comme des retours à la ligne, tout le reste étant échappé.
- **Lien utilisateur ↔ intervenant par le nom** : le premier mot de `users.name` = `NomIntervenant`, le deuxième = `PrenomIntervenant`. Les noms composés ne sont pas gérés.
- **Gabarits Excel** : un fichier par mois et par année, nom reconstruit par le code (« Aout » sans accent) ; seuls ceux de 2024 existent en local.
- **Cron OVH** : au mieux un passage par heure, à minute fixe. Une tâche « lundi 8 h 00 » ne part que si le passage tombe à 8 h 00 pile.
- **Volume** : 3 777 sessions Gescof pour la seule année 2024 en local ; la production en a davantage.

## Exigences tirées des défauts de plannEDL

Défauts relevés le 2026-12-15 dans plannEDL, à ne pas reproduire. Certaines rejoignent les Invariants de `CLAUDE.md`.

**Sécurité**
- Tout droit se vérifie côté serveur (middleware ou Policy), jamais seulement par le menu ; le rôle ne vient jamais d'un formulaire envoyé par un non-admin.
- Aucune action destructive en GET ; protection CSRF partout.
- Un formateur n'agit que sur ses propres données.
- Toute donnée affichée est échappée : les données Gescof ne sont pas fiables. Pas de HTML construit dans un contrôleur.
- Fichiers générés (ICS, relevés) servis par une route authentifiée, jamais écrits dans `public/`.
- Un ICS est construit côté serveur à partir de l'événement, pas à partir de champs renvoyés par le navigateur.
- Import : suppression de la plage et import dans une même transaction.
- Mots de passe : 8 caractères minimum ; tentatives de connexion et de « mot de passe oublié » limitées.
- `APP_DEBUG` désactivé en production, en-têtes de sécurité (CSP), dépendances maintenues.

**Performance**
- Jours fériés mis en cache, pas d'appel d'API à chaque affichage.
- Aucun chargement de table entière : requêtes limitées à la période affichée, pagination côté serveur.
- Index sur `DateSession`, `DateIndispo` et `NomIntervenant` (ajout compatible).
- Aucune vérification de schéma (`Schema::hasColumn`) pendant une requête.
- Aucune ressource par CDN ; front compilé par Vite.

**Exploitation**
- Aucun identifiant en dur (plannEDL envoie la notification d'import à l'utilisateur n° 1) : destinataires choisis par rôle ou par réglage.
- Orthographe des mois unique dans tout le code.
