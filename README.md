# helm-access-requests

Demandes d'accès **lecture seule** (30 jours) pour le dépôt
[dso-conseils/oap](https://github.com/dso-conseils/oap) et son package GHCR associé —
chart Helm : `oci://ghcr.io/dso-conseils/charts/oap-stack`.

1. Ouvrir une issue via **Issues → New issue → "Demande d'accès au package Helm OAP"**
   (ou directement : https://github.com/dso-conseils/helm-access-requests/issues/new?template=access-request.yml)
   et remplir le formulaire (société, e-mail, cas d'usage). L'accès est accordé au compte
   GitHub connecté (auteur de l'issue) : aucun droit n'est donné sur les repos privés.
2. Vous recevez une notification e-mail à chaque étape. Après validation, le token vous est envoyé manuellement par e-mail par DSO Conseils.
3. Après approbation, utiliser le **token qui vous est transmis** avec le nom d'utilisateur
   du registre **`dso-conseils-bot`** (indiqué dans l'issue et dans l'e-mail de notification) :
   ```bash
   helm registry login ghcr.io -u dso-conseils-bot --password-stdin <<< "<token>"
   helm pull oci://ghcr.io/dso-conseils/charts/oap-stack --version <X.Y.Z>
   ```
   (Variante sans token remis : avec votre propre PAT `read:packages`, utilisez votre propre
   login : `helm registry login ghcr.io -u <votre-login> --password-stdin <<< "$(gh auth token)"`.)
4. L'accès est révoqué automatiquement après 30 jours.

> Ce dépôt est public : ne jamais y publier de token, secret ou donnée sensible.

---
*Administration : dso-conseils/outils*
