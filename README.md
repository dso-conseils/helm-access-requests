# helm-access-requests

Demandes d'accès **lecture seule, sans limite de temps**, aux packages publiés par
**dso-conseils** sur GHCR (`ghcr.io/dso-conseils`) — charts Helm, images.

Le lien de demande est **unique**, quelle que soit l'application d'origine :
toutes les documentations du site web donnent le même lien.

1. Ouvrir une issue via **Issues → New issue → "Demande d'accès aux packages"**
   (ou directement : https://github.com/dso-conseils/helm-access-requests/issues/new?template=access-request.yml)
   et remplir le formulaire (société, cas d'usage). L'accès est accordé au compte
   GitHub connecté (auteur de l'issue) : aucun droit n'est donné sur les repos privés.
2. Vous recevez une notification e-mail à chaque étape. Quand DSO Conseils pose le tag
   **`approved`**, le workflow accorde **automatiquement** au compte auteur de l'issue le
   droit **read (pull)** sur les repos liés dont héritent les packages `ghcr.io/dso-conseils`,
   **sans limite de temps**. Quand DSO Conseils **ferme l'issue**, un e-mail est envoyé
   automatiquement avec la procédure de création de votre propre token.
3. Créer votre propre token (aucun token ne vous est remis) : GitHub → **Settings →
   Developer settings → Personal access tokens → Tokens (classic) → Generate new token**,
   scope minimal **`read:packages`** (variante : `gh auth token` si vous utilisez la CLI `gh`).
   Puis :
   ```bash
   helm registry login ghcr.io -u <votre-login> --password-stdin <<< "<votre-token>"
   helm pull oci://ghcr.io/dso-conseils/<chart> --version <X.Y.Z>
   ```
   Ne placez jamais le token dans les valeurs Helm, les fichiers Git ou les journaux.

> Ce dépôt est public : ne jamais y publier de token, secret ou donnée sensible.

---
*Administration : dso-conseils/outils*
