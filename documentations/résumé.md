# helm-access-requests — résumé

> Fiche signalétique. **Mise à jour obligatoire avant chaque push** (règles communes : `devs/.ai/README.md`).

| | |
|---|---|
| **Rôle** | Portail public de demandes d'accès en lecture seule aux packages GHCR de dso-conseils (par issues GitHub).<br>- Quand : à chaque label `approved:<appli>` ou `approved` (grant `pull` sur le repo de chaque package de l'appli) ou `refused:<appli>`/`rejected` (refus avec champ Raison prérempli) — chaque appli est décidée séparément et récapitulée dans un commentaire de suivi.<br>- Comment : formulaire à cases à cocher (multi-applis, options générées depuis `.github/applications.yml`) + workflows GitHub Actions + messages éditables dans `.github/messages/`. |
| **Technos** | GitHub Actions (runner ubuntu-24.04) — packages majeurs :<br>- actions/github-script@v7 (job triage), @v9 (job on-label) |
| **Déploiement** (modes utilisateur final) | aucun mode local/docker/helm/k8s — portail GitHub (issue form) ; guide : [utilisation.md](utilisation.md) |
| **Tests** | aucun (0 fichiers) — vérifié en conditions réelles par issues de test |
| **GitHub** | [https://github.com/dso-conseils/helm-access-requests.git (public)](https://github.com/dso-conseils/helm-access-requests.git (public))<br>- versions (tags git) : aucune<br>- synchro main : `[à jour]` |
| **Dépendances amont** | aucun (portail sans code applicatif) |
| **Artefacts publiés** | aucun |
| **Fichiers inter-répertoires** | aucun |
| **Plan** | [plan.md](plan.md) |
| **Alertes** | - JAMAIS de token/secret dans une issue ou un commentaire (repo public)<br>- le workflow ne réagit aux labels que si `on.issues.types` contient `labeled`<br>- dans actions/github-script v7, `github` est une instance Octokit : `github.getOctokit` n'existe pas ; la factory `getOctokit` du scope n'existe qu'en v9 (job on-label donc en v9)<br>- le lien d'invitation `https://github.com/<org>/<repo>/invitations` ne fonctionne que connecté au compte invité<br>- PUT collaborators pour un user externe à l'org crée une invitation EN ATTENTE : l'invité doit l'accepter ; un collaborator read voit le repo ET peut tirer les packages GHCR liés<br>- AUCUN endpoint REST pour droits package par utilisateur (404) : gestion d'accès package = UI uniquement<br>- le secret ACCESS_ADMIN_TOKEN contient le token OAuth gho_ de la CLI gh (scopes fixes incl. repo+admin:org, PAS read:packages)<br>- repo public : `blank_issues_enabled: false` pour canaliser les demandes via le formulaire |
