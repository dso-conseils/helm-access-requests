# helm-access-requests

Demandes d'accès **lecture seule** (30 jours) au package Helm OAP publié sur
`oci://ghcr.io/dso-conseils/charts/oap-mandate`.

## Pour le client

1. Ouvrir une issue via **Issues → New issue → "Demande d'accès au package Helm OAP"**
   (ou directement : https://github.com/dso-conseils/helm-access-requests/issues/new?template=access-request.yml)
   et remplir le formulaire (société, e-mail, **compte GitHub**, cas d'usage).
2. Vous recevez une notification e-mail à chaque étape.
3. Après approbation, utiliser le **token qui vous est transmis** avec le nom d'utilisateur
   du registre **`dso-conseils-bot`** (indiqué dans l'issue et dans l'e-mail de notification) :
   ```bash
   helm registry login ghcr.io -u dso-conseils-bot --password-stdin <<< "<token>"
   helm pull oci://ghcr.io/dso-conseils/charts/oap-mandate --version <X.Y.Z>
   ```
   (Variante sans token remis : avec votre propre PAT `read:packages`, utilisez votre propre
   login : `helm registry login ghcr.io -u <votre-login> --password-stdin <<< "$(gh auth token)"`.)
4. L'accès est révoqué automatiquement après 30 jours.

> Ce dépôt est public : ne jamais y publier de token, secret ou donnée sensible.

## Pour DSO01 (validation, dans l'issue)

| Commande | Effet |
| --- | --- |
| `/approve [nom]` | accorde `read` sur le package au compte GitHub du formulaire, commente les instructions, ferme l'issue (label `approved`). `nom` (optionnel, défaut `acces-<login>-<AAAA-MM>`, nettoyé et tronqué à 40 caractères) est repris dans le commentaire — donc dans l'e-mail de notification GitHub envoyé au client — et posé comme label `token-<nom>` pour traçabilité. En variante bot, utiliser ce nom comme `note` du fine-grained PAT |
| `/reject <raison>` | la raison est **obligatoire** (protection anti-clic) ; ferme l'issue (label `rejected`), le client la voit et est notifié |
| `/more-info <question>` | label `more-info`, le client répond dans l'issue |

Seul un membre avec le rôle **OWNER** de l'org peut exécuter ces commandes.

## Expiration (sans scheduler)

Les permissions de package GHCR n'ont pas de date d'expiration. La révocation des accès
de plus de 30 jours est faite par le job `sweep` du workflow, déclenché :

- à chaque nouvelle demande (`on: issues`), et
- manuellement : `gh workflow run access.yml -R dso-conseils/helm-access-requests`

(Le `schedule:` de GitHub étant best-effort, on ne s'appuie pas dessus.)

## Configuration requise (une fois)

- Secret `ACCESS_ADMIN_TOKEN` : PAT **classique** de DSO01 avec le scope `admin:org`
  (gestion des permissions de packages de l'org). Ne pas utiliser le `GITHUB_TOKEN`.
- Labels : `access-request`, `pending`, `approved`, `rejected`, `more-info`, `expired`.

## Variante « token remis au client » (compte bot)

GitHub ne permet pas de créer de PAT via l'API (création web uniquement), donc cette
variante comporte une étape manuelle :

1. Créer un compte `dso-conseils-bot` dans l'org (gratuit en plan Free) et lui donner
   une fois pour toutes le rôle `read` sur le package.
2. Sur `/approve`, DSO01 crée manuellement dans l'interface du compte bot un
   **fine-grained PAT** : note = nom du client, expiration = J+30, lecture seule sur le
   package. GitHub expire le token automatiquement (aucun cron).
3. Envoyer le token au client **par e-mail** (jamais dans l'issue publique), avec le nom
   d'utilisateur du registre **`dso-conseils-bot`** (déjà indiqué dans le commentaire
   `/approve`) :
   `helm registry login ghcr.io -u dso-conseils-bot --password-stdin <<< "<token>"`
4. Nettoyer les tokens expirés du bot (limite : 50 fine-grained PATs par compte) lors
   des demandes suivantes.
