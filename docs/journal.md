# Journal

Historique daté du projet, du plus récent au plus ancien.

## 2026-12-17

- Analyse des gabarits du relevé mensuel (lecture seule des fichiers 2024 et de `DataExportController.php` de plannEDL) : seules les lignes 5, 9 et 11 changent d'un mois à l'autre ; deux modèles (5 et 6 semaines) suffisent. Détail et défauts relevés dans `docs/import-export.md` § Analyse des gabarits ; R4 précisée, R7 ajoutée (`docs/decisions.md`), à valider.

## 2026-12-16

- Maquettes HTML statiques dans la charte EDL (`docs/maquettes/`, CSS commun `assets/charte.css`) : gestion des données, calendrier, profil formateur, utilisateurs, connexion, préparations. Nom officiel de l'outil : **PlannEDL**. La police EDL Abel (commerciale) est exclue du dépôt (`.gitignore`).

## 2026-12-15

- Dépôt Git créé et poussé : https://github.com/FaeNoRi/planning-edl (branche `main`).
- Cadrage de la refonte de plannEDL. Décisions D1 à D10 (`docs/decisions.md`).
- Création du dossier `planning-edl` : `CLAUDE.md`, `docs/` (decisions, plan, existant, schema et import-export repris de plannEDL, journal). Aucun code.
- Relevé de l'existant (`docs/existant.md`) : fonctions à reconstruire, contraintes héritées, exigences tirées des défauts de plannEDL.
