# helm-access-requests — plan (todo)

Chaque entrée : **titre en gras**, puis le contexte en paragraphe (pourquoi ça génère une erreur, et quelle mise à jour du code est nécessaire).

- [ ] **Ne rien publier de secret dans les issues (le dépôt est public)**
  Le dépôt `helm-access-requests` est public : chaque issue et chaque commentaire est lisible par n'importe qui sur Internet. Or le workflow poste des commentaires automatiques et rien dans le code n'empêche un token ou un secret d'y être collé (par un message éditable `.github/messages/` ou un commentaire manuel). Cela provoquerait une fuite publique immédiate. À faire : ajouter un scan de secrets en CI (ex. gitleaks) qui bloque tout commit ou commentaire contenant un pattern de token.

- [ ] **Aligner le job `triage` sur github-script v9**
  Depuis la v7 de `actions/github-script`, `github` est directement une instance Octokit : `github.getOctokit(...)` n'existe plus et provoque `TypeError: github.getOctokit is not a function` (erreur déjà rencontrée et corrigée dans le job `on-label`). Le job `triage` tourne encore en v7 (ligne 31 de `access.yml`) : anyone y ajoutant un appel à `getOctokit` (ex. pour un second token) déclencherait la même erreur. À faire : passer le job `triage` en `@v9` comme `on-label`.

- [ ] **Le workflow ne réagit aux labels que si `labeled` est dans `on.issues.types`**
  Si `labeled` est retiré de la liste `types: [opened, labeled, closed]` (ligne 5 de `access.yml`), poser un label `approved:<app>` ne déclenche aucun job : pas de grant, pas de mail, l'issue reste en `pending` sans explication. Erreur silencieuse. À faire : garder `labeled` dans les types, ou ajouter un garde-fou qui commente l'issue quand un label `approved:*` est posé sans déclencher le workflow.

- [ ] **Le lien d'invitation ne fonctionne que connecté au compte invité**
  Le lien direct `https://github.com/<org>/<repo>/invitations` (envoyé par GitHub et repris dans le commentaire de suivi et le mail de fermeture) ne mène nulle part si le navigateur est connecté à un autre compte GitHub : page 404 ou silence. C'est ce qui a bloqué l'acceptation de l'invitation `oap` pendant la session. Comportement de la plateforme, pas corrigeable dans notre code ; à faire : s'assurer que `utilisation.md` et `administration.md` expliquent toujours d'ouvrir le lien connecté au compte demandeur (c'est le cas aujourd'hui).

- [ ] **Un collaborateur read voit tout le repo privé, pas seulement le package GHCR**
  Le grant `pull` se fait au niveau du repo (`PUT /repos/{org}/{repo}/collaborators/{user}`) car il n'existe aucun endpoint REST pour donner un droit sur un package à un utilisateur (404 confirmé). Conséquence : un invité qui accepte voit le code source du repo privé (ex. `vcfa_mock_server`), pas seulement l'image GHCR, et voit tous les repos auxquels il a été invité. À faire : limiter le grant au seul repo concerné par la demande (lien de formulaire dédié par repo — voir entrée ci-dessous).

- [ ] **Lien de formulaire dédié par repo, grant limité au seul repo du lien**
  Pour réduire l'exposition ci-dessus, chaque documentation d'application pointerait vers son propre lien de formulaire, et le workflow n'accorderait le `pull` que sur le repo indiqué par ce lien, sans champ manuel « application ». Décision en suspens : ne PAS faire maintenant.

- [ ] **Le secret `ACCESS_ADMIN_TOKEN` a des scopes fixes non modifiables**
  C'est le token OAuth (`gho_`) de la CLI gh d'un owner de l'org (scopes constatés : `admin:org`, `admin:public_key`, `delete_repo`, `gist`, `repo`, `workflow` — sans `read:packages`). Il ne peut pas être régénéré avec d'autres scopes depuis la CLI. Si un jour le grant doit passer par l'API packages, il faudra créer un PAT dédié côté compte de service. À faire : documenter ce point dans `administration.md` (c'est le cas) et créer le PAT dédié le jour où ce besoin apparaît.

- [ ] **Les issues vides sont désactivées (`blank_issues_enabled: false`)**
  Choix de configuration (`.github/ISSUE_TEMPLATE/config.yml`) pour canaliser toutes les demandes via le formulaire structuré. Si quelqu'un le repasse à `true`, des demandes hors formulaire (sans cases cochées) arriveront et le workflow les traitera comme « aucune appli cochée ». À faire : garder `false`, et rendre le job `triage` explicite quand aucune application n'est cochée (message « cochez au moins une application »).

- [ ] **Docs du web-site à mettre à jour quand déployé**
  Le site web pointe vers le lien unique de demande d'accès ; à mettre à jour quand le portail sera déployé en production.
