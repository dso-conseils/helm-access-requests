# helm-access-requests — résumé

> Fiche signalétique. **Mise à jour obligatoire avant chaque push** (règles communes : `devs/.ai/README.md`).

| | |
|---|---|
| **Rôle** | Portail public de demandes d'accès en lecture seule aux packages GHCR de dso-conseils (par issues GitHub).<br>- Quand : à chaque label `approved:<appli>` ou `approved` (grant `pull` sur le repo de chaque package de l'appli) ou `refused:<appli>`/`rejected` (refus avec champ Raison prérempli) — chaque appli est décidée séparément et récapitulée dans un commentaire de suivi.<br>- Comment : formulaire à cases à cocher (multi-applis, options générées depuis `.github/applications.yml`) + workflows GitHub Actions + messages éditables dans `.github/messages/`. |
| **Technos** | GitHub Actions (runner ubuntu-24.04) — packages majeurs :<br>- actions/github-script@v7 (job triage), @v9 (job on-label) |
| **Déploiement** (modes utilisateur final) | aucun mode local/docker/helm/k8s — portail GitHub (issue form) ; guide : [utilisation.md](utilisation.md) |
| **Tests** | aucun (0 fichiers) — vérifié en conditions réelles par issues de test |
| **GitHub** | [https://github.com/dso-conseils/helm-access-requests.git (public)](https://github.com/dso-conseils/helm-access-requests.git (public))<br>- versions (tags git) : v1.0.0<br>- synchro main : `[à jour]` |
| **Dépendances amont** | aucun (portail sans code applicatif) |
| **Artefacts publiés** | aucun |
| **Fichiers inter-répertoires** | aucun |
| **Plan** | [plan.md](plan.md) |
