# helm-access-requests — fonctionnement

Portail public de demandes d'accès **lecture seule, sans limite de temps**, aux packages GHCR de `dso-conseils` (`ghcr.io/dso-conseils`), par issues GitHub.

## Mécanique

1. **Demande** : l'utilisateur ouvre une issue via le formulaire `.github/ISSUE_TEMPLATE/access-request.yml` (cases à cocher `applications` — options générées depuis `.github/applications.yml` —, société obligatoire, cas d'usage facultatif).
2. **Triage** (job `triage` de `.github/workflows/access.yml`, déclenché sur `issues[opened]`) : labels `access-request` + `pending`, commentaire de bienvenue (`.github/messages/welcome.md`), commentaire de suivi (`.github/messages/status.md`, marker `<!-- choix-acces`).
3. **Validation par application** (job `on-label`, déclenché sur `issues[labeled]`) : au label `approved:<appli>` (ou `approved` global = toutes les applis cochées), le workflow accorde au compte auteur de l'issue le droit `pull` sur le repo de **chaque package** de l'appli (dernier segment du chemin GHCR) via `PUT /repos/{org}/{repo}/collaborators/{user}` avec `ACCESS_ADMIN_TOKEN` (client Octokit secondaire créé par `getOctokit`, github-script v9). Le commentaire de suivi est mis à jour (ligne « ✅ accès accordé » avec packages, liens d'invitation `https://github.com/<org>/<repo>/invitations` et doc). Refus (`refused:<appli>`/`rejected`) : ligne « ❌ refusé » + commentaire prérempli `.github/messages/reject.md` (champ Raison à compléter par le valideur).
4. **Notification de fermeture** (job `notify-on-close`, `issues[closed]`) : si au moins une appli approuvée, commentaire avec la procédure (accepter les invitations via les liens directs, créer un PAT classic `read:packages`, `helm registry login ghcr.io` + `helm pull`) — notifie le demandeur par e-mail.

## Fichiers clés

- `.github/applications.yml` — source de vérité des applis (name/repo/doc/packages).
- `.github/workflows/access.yml` — triage / on-label / notify-on-close.
- `.github/workflows/sync-issue-form.yml` — sur modification de `applications.yml` (ou manuel) : régénère les options du formulaire, pré-crée les labels `approved:<app>`/`refused:<app>`, commit auto.
- `.github/messages/` — welcome.md, status.md (`{{LINES}}`), reject.md (`{{APP}}`).
- `.github/ISSUE_TEMPLATE/config.yml` — `blank_issues_enabled: false`.
