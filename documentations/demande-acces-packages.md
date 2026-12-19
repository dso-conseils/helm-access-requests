# Demande d'accès aux packages GHCR de dso-conseils

Accès **lecture seule, sans limite de temps**, aux packages publiés par **dso-conseils**
sur GHCR (`ghcr.io/dso-conseils`) — charts Helm, images.

## 1. Ouvrir une demande

Ouvrir une issue via **Issues → New issue → « Demande d'accès aux packages »**
(ou directement : https://github.com/dso-conseils/helm-access-requests/issues/new?template=access-request.yml)
et remplir le formulaire :

- **Applications concernées** (cases à cocher, au moins une) : la liste est générée
  depuis `.github/applications.yml` ;
- **Nom de la société** (obligatoire) ;
- **Cas d'usage** (facultatif).

L'accès est accordé au **compte GitHub auteur de l'issue**.

## 2. Validation par application

Chaque application cochée est validée **séparément** par DSO Conseils, qui pose sur
l'issue le label `approved:<application>` (ou `approved` pour toutes les applications
cochées). Le workflow accorde alors automatiquement à l'auteur de l'issue le droit
**pull** sur le repo de chaque package GHCR de l'application (le dernier segment du
chemin `ghcr.io/dso-conseils/<repo>`), sans limite de temps. Un refus se traduit par
le label `refused:<application>` (ou `rejected`) et un commentaire prérempli avec un
champ « Raison ».

Un récapitulatif de la demande (état de chaque application) est maintenu à jour dans
un commentaire de suivi de l'issue, et une notification e-mail est envoyée à chaque étape.

Pour un compte extérieur à l'organisation, l'ajout comme collaborateur crée une
**invitation en attente** par repo : elle doit être acceptée, au choix via l'e-mail
d'invitation GitHub, la cloche de notifications, ou le **lien direct**
`https://github.com/dso-conseils/<repo>/invitations` (à ouvrir en étant connecté au
compte demandeur — connecté en un autre compte, le lien ne mène nulle part). Les
liens directs des repos approuvés sont listés dans le commentaire de suivi de l'issue
et dans le commentaire de procédure envoyé à la fermeture.

## 3. Procédure envoyée à la fermeture

Quand DSO Conseils **ferme l'issue** avec au moins une application approuvée, un
commentaire contenant la procédure ci-dessous est posté (il notifie le demandeur par
e-mail) :

1. **Accepter l'invitation de collaboration** reçue pour chaque repo approuvé.
2. **Créer votre propre token** (aucun token ne vous est remis) : GitHub → **Settings →
   Developer settings → Personal access tokens → Tokens (classic) → Generate new token**,
   scope minimal **`read:packages`** (variante CLI : `gh auth login` puis `gh auth token`).
3. **Utiliser le token** :
   ```bash
   helm registry login ghcr.io -u <votre-login> --password-stdin <<< "<votre-token>"
   helm pull oci://ghcr.io/dso-conseils/<chart> --version <X.Y.Z>
   # image :
   # docker login ghcr.io -u <votre-login> --password-stdin <<< "<votre-token>"
   # docker pull ghcr.io/dso-conseils/<image>:<tag>
   ```

> Ce dépôt est public : ne jamais y publier de token, secret ou donnée sensible.
