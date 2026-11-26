# Areon · From Car to Dar — suivi du stand Casablanca

Site de suivi du projet (GitHub Pages) : une page, un fichier de données, des liens personnels par intervenant.

## Liens par intervenant

Une fois GitHub Pages activé, l'adresse sera `https://<compte>.github.io/areon-ops/`. Chaque intervenant reçoit sa vue :

| Intervenant | Lien |
| --- | --- |
| Vue d'ensemble | `…/areon-ops/` |
| Spasud | `…/areon-ops/#spasud` |
| Distributeur Areon | `…/areon-ops/#distributeur` |
| Chargé de compte | `…/areon-ops/#compte` |
| Fabricant stand | `…/areon-ops/#fabricant` |
| Imprimeur | `…/areon-ops/#imprimeur` |
| Agence d'animation | `…/areon-ops/#animation` |
| Hôtesses (saisie des ventes) | `…/areon-ops/#ventes` |

Le site a 4 onglets : Aperçu, Tâches, Ventes, Journal (barre en bas de l'écran sur téléphone). Les liens d'intervenant ouvrent directement l'onglet Tâches filtré sur leurs tâches. Astuce : sur téléphone, « Ajouter à l'écran d'accueil » pour l'ouvrir comme une application.

## Comment ça marche

1. Chaque intervenant ouvre son lien et coche ce qu'il a terminé.
2. Il appuie sur « Envoyer à Spasud sur WhatsApp » : le message liste les tâches cochées.
3. Spasud fait la mise à jour en mode admin (ou la colle dans Claude), puis publie le nouveau `data.enc.json`. Le site se met à jour pour tout le monde en une à deux minutes.

Les cases cochées par un intervenant restent sur son téléphone (marquées « Coché ici, à confirmer ») tant que la mise à jour officielle n'est pas faite.

## Codes d'accès

Le site s'ouvre sur un écran de code. Les données sont **chiffrées** dans `data.enc.json` (AES-256, clé dérivée du code par PBKDF2) : sans code, le fichier est illisible.

- **Code d'accès** : à donner aux intervenants. Lecture, cases à cocher et envoi WhatsApp.
- **Code admin** : à garder pour Spasud et les personnes de confiance. Permet de modifier les statuts et les dates, d'ajouter des tâches et des notes, de saisir les ventes, les prix et le stock, et de changer les deux codes.

Les modifications admin restent sur l'appareil jusqu'à leur publication : bouton « Publier », puis coller le contenu dans `data.enc.json` sur GitHub (crayon, tout sélectionner, coller, Commit). Publier sur GitHub demande un compte qui a accès au dépôt.

Limites : un code numérique protège bien des visiteurs, pas d'une attaque déterminée sur le fichier ; gardez des codes de 8 chiffres ou plus et changez-les si un code circule trop. Les documents du dossier `livrables/` ne sont pas chiffrés.

## Fichiers

- `index.html` : la page (aucune dépendance, police Figtree via Google Fonts).
- `data.enc.json` : données chiffrées (projet, intervenants, phases, escales, jalons, tâches, ventes, journal).
- `livrables/` : dossier technique, cahier des visuels, rendus 3D.

### Format d'une tâche

```json
{"id": "T42", "title": "…", "who": "fabricant", "phase": "fab", "due": "2026-12-12", "status": "todo", "note": "…", "link": "livrables/…"}
```

`status` : `todo`, `doing`, `done` ou `blocked`. `who` : un identifiant d'intervenant. `phase` : un identifiant de phase.

## Activer GitHub Pages

Settings → Pages → Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.

Le numéro WhatsApp de Spasud (champ `project.whatsapp`) est dans les données chiffrées : demandez à Claude de l'ajouter.

## Ventes et stock

- `products` : une ligne par référence (`type` : `voiture`, `maison` ou `duo`), avec `price` (MAD) et `stock` de départ, une fois validés par le distributeur.
- `sales` : une ligne par produit et par jour, ex. `{"date": "2026-12-18", "product": "MGO", "qty": 4}`. L'escale est déduite de la date.

L'hôtesse saisit ses ventes en bas de la page et les envoie sur WhatsApp ; Spasud colle le message dans Claude, qui ajoute les lignes à `sales` ; en mode admin, le bouton « Ajouter au tableau » le fait directement. Le tableau calcule le stock restant (alerte sous 20 %), la meilleure vente et la part maison.
