# helm-access-requests — administration

## Ajouter / retirer une application

Modifier `.github/applications.yml` (source de vérité) et pousser sur `main` : le workflow `sync-issue-form` régénère automatiquement les options du formulaire d'issue et pré-crée les labels `approved:<app>` / `refused:<app>`. Aucune autre action requise.

Chaque entrée : `name`, `repo` (org/repo), `doc` (URL), `packages` (liste de chemins GHCR ; le grant `pull` couvre le repo de chaque package = dernier segment du chemin). Un package partagé (ex. le mock `ghcr.io/dso-conseils/vcfa_mock_server`) se déclare dans `packages` des applis qui en ont besoin ; il n'est pas proposé comme application.

## Valider / refuser une demande (valideur)

Sur l'issue de demande, poser le label :
- `approved:<appli>` — accorde `pull` sur les repos des packages de cette appli, met à jour le suivi ;
- `approved` — accorde toutes les applis encore cochées dans le formulaire de l'issue ;
- `refused:<appli>` / `rejected` — refus : commentaire prérempli avec champ « Raison » à éditer.

Les labels `approved:<app>`/`refused:<app>` sont pré-créés automatiquement. Le commentaire de suivi (marker `<!-- choix-acces`) est mis à jour à chaque décision ; à la fermeture de l'issue, la procédure est envoyée par e-mail si une appli est approuvée.

## Secrets et permissions

- Secret repo `ACCESS_ADMIN_TOKEN` : token OAuth (`gho_`) de la CLI gh d'un owner de l'org, scopes fixes incluant `repo` + `admin:org` (non modifiables, PAS `read:packages`). Utilisé uniquement par le job `on-label` via `getOctokit(ACCESS_ADMIN_TOKEN)` (github-script v9) pour les `PUT collaborators`. Ne jamais le publier (repo public).
- `GITHUB_TOKEN` du workflow : `issues: write` par job.

## Points d'attention

- Le lien d'invitation `https://github.com/<org>/<repo>/invitations` ne fonctionne que **connecté au compte invité** ; connecté autrement, il ne mène nulle part.
- Pour un compte externe à l'org, le grant crée une **invitation en attente** (à accepter par l'invité, par e-mail ou via les liens directs listés dans le suivi).
- Un collaborator `read` voit le repo privé **et** peut tirer les packages GHCR liés (héritage repo → package) ; il n'existe aucun endpoint REST de droits par package (404).
- Les options de cases à cocher d'un issue form doivent être des objets `{label: ...}` (pas des strings), sinon le formulaire apparaît vide.
- Ne jamais poser de token/secret dans une issue ou un commentaire (repo public).
