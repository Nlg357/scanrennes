# ScanRennes

Carte du métro STAR de Rennes en un seul fichier HTML, publiée sur GitHub Pages :
**https://nlg357.github.io/scanrennes/**

## Contenu

- **Ligne a** (VAL 208, rames 01 à 30) : J.F. Kennedy ↔ La Poterie, 15 stations.
- **Ligne b** (Cityval, rames 51 à 75) : Saint-Jacques – Gaîté ↔ Cesson – Viasilva, 15 stations.
- Fond de carte vectoriel MapLibre GL (OpenFreeMap, données OpenStreetMap), net à tous les zooms.
- Tracés issus du GTFS STAR, projetés en coordonnées réelles : les lignes suivent le corridor existant.
- Rames animées le long des tracés, avec les numéros de parc réels du réseau.

## Limites connues

- Les positions sont estimées d'après les horaires théoriques STAR (une rame toutes les 85 s sur la a, 135 s sur la b) : ce n'est pas un flux temps réel officiel.
- Le flux GTFS-RT `vehicle-position` de STAR ne publie pas les numéros de rame du métro : l'affectation rame ↔ position est estimée.
- La page charge MapLibre GL et le style OpenFreeMap depuis un CDN : une connexion est nécessaire au premier affichage.

## Sources

- Tracés et horaires : GTFS STAR, data.explore.star.fr.
- Fond de carte : © OpenStreetMap contributors (ODbL), tuiles OpenFreeMap / OpenMapTiles.
- Numérotation du parc : Wikipédia, Matériel roulant du métro de Rennes.

## Licence

Code sous MIT. Les données cartographiques restent sous ODbL, les horaires sous la licence ouverte de Rennes Métropole.
