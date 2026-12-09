# ScanRennes

Carte du métro STAR de Rennes en un seul fichier HTML, publiée sur GitHub Pages :
**https://nlg357.github.io/scanrennes/**

## Contenu

- **Ligne a** (VAL 208, rames 01 à 30) : J.F. Kennedy ↔ La Poterie, 15 stations.
- **Ligne b** (Cityval, rames 51 à 75) : Saint-Jacques – Gaîté ↔ Cesson – Viasilva, 15 stations.
- Fond de carte OpenStreetMap assemblé en une image, zoomable jusqu'à 1,6×.
- Position des rames estimée d'après les horaires théoriques STAR : une rame toutes les 85 s sur la a, 135 s sur la b.
- Numéros de rame : numérotation réelle du parc, affectation estimée.

## Limites connues

- Ce n'est pas un flux temps réel officiel : les positions sont calculées, pas reçues de Keolis.
- Le flux GTFS-RT `vehicle-position` de STAR ne publie pas les numéros de rame du métro.
- Le fond de carte est une image raster : au-delà de 1,6× il se pixellise.
- Tout tient dans `index.html` (environ 700 Ko), image comprise, sans dépendance externe.

## Utilisation

Ouvrir l'adresse, ou télécharger `index.html` et l'ouvrir dans un navigateur : la page fonctionne hors ligne.

## Sources

- Tracés et horaires : GTFS STAR, data.explore.star.fr.
- Fond de carte : © OpenStreetMap contributors (ODbL).
- Numérotation du parc : Wikipédia, Matériel roulant du métro de Rennes.

## Licence

Code sous MIT. Les données cartographiques restent sous ODbL, les horaires sous la licence ouverte de Rennes Métropole.
