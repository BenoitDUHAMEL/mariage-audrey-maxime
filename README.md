# Album de mariage d'Audrey & Maxime

Site statique : 1 537 photos en 15 chapitres, 7 vidéos, diaporama et favoris. Aucune installation ni compilation.

## Voir le site chez soi

    python3 -m http.server 8000

Puis ouvrir http://localhost:8000. Ouvrir `index.html` par double-clic ne suffit pas, car la page charge `data.json`.

## Où se trouve quoi

| Élément | Contenu |
| --- | --- |
| `index.html` | Toute la page : textes, style et fonctionnement |
| `data.json` | Une photo par ligne : chapitre, numéro, heure, identifiant Drive, position dans les planches |
| `f/` | Photos de la page d'accueil et guirlande de fleurs |
| `t/` | Planches de vignettes |
| `p/` | Planches des photos en grand, 4 par planche |
| `v/` | Vidéos et leurs images d'attente |
| `film/` | Film récapitulatif de 4 min 16 : Full HD (275 Mo, stocké avec Git LFS) et version téléphone (59 Mo) |
| `outils/` | Scripts utilisés pour trier les photos et fabriquer les planches |

## Modifications courantes, dans le script d'`index.html`

- **Retirer une photo** : ajouter son identifiant Drive dans `RETIREES`. C'est la partie entre `/d/` et `/view` du lien « Original ». La photo n'est plus affichée, mais elle reste dans sa planche et dans `data.json`.
- **L'ajouter aux incontournables** : même identifiant, dans `EN_AVANT`.
- **Renommer un chapitre ou changer l'ordre** : tableau `CHAP`.
- **Retrouver plusieurs photos d'un coup** : les mettre en favoris sur le site, puis « Copier les liens des originaux ».

## Mettre en ligne

N'importe quel hébergeur de site statique convient : il suffit d'y déposer le contenu du dossier. Le site montre beaucoup d'invités et des enfants : penser à leur accord avant de le rendre public.

## Comment les photos ont été choisies

Le Drive contient 6 840 photos. Une seule version couleur est gardée par cliché, puis une seule photo par rafale, choisie automatiquement (netteté, yeux ouverts, sourires). Les originaux restent sur Google Drive.

Les scripts d'`outils/` sont fournis pour référence. Ordre : `list`, `dl`, `an`, choix d'une version par cliché (étape faite à la main, non incluse), `emb`, `clus`, `build`, `home`.
