# Atlas 3D · Géographie

**Visualiser un territoire français en 3D, couche par couche : relief, eau, occupation du sol, routes, bâti et limites.**

👉 **[Ouvrir l'Atlas 3D](https://moustaphaadiop2001-prog.github.io/atlas-3d/)** · 🎬 [Vidéo de démonstration](Saint-Chamond_3D_simulation_eau.mp4)

![Aperçu de l'Atlas 3D](apercu.png)

## Le projet

L'Atlas 3D prolonge mon étude SIG du risque d'inondation à Saint-Chamond (Loire), réalisée sous QGIS en L3 Géographie et aménagement du territoire (Université Jean Monnet, Saint-Étienne, 2024-2025). Mes cartes montraient le Gier, son bassin versant, le relief et une zone vulnérable anthropisée installée dans la vallée. Je voulais montrer comment ces couches se superposent en 3D, puis appliquer la même lecture à n'importe quelle commune de France.

L'interface s'inspire des atlas d'anatomie en 3D. Chaque « système » géographique s'affiche, s'isole, se règle en transparence ou s'écarte des autres en vue éclatée.

## Fonctionnalités

- **Recherche** de n'importe quelle commune française (avec son contour officiel), d'une adresse, d'un lieu-dit ou de coordonnées
- **Relief** à partir du MNT de l'IGN, habillé en couleurs d'altitude, en orthophoto, en Plan IGN ou en OpenStreetMap, et découpable sur la limite communale
- **Couches** : cours d'eau, occupation du sol, routes, bâti en 3D, limite communale
- **Vue éclatée** des couches, **isolement** d'une couche, réglage de l'opacité
- **Identification au clic** : nature, nom, altitude et pente d'un bâtiment, d'une route, d'un cours d'eau ou d'une zone
- **Profil topographique** entre deux points
- **Simulation de niveau d'eau** avec la part du territoire située sous le niveau choisi
- **Import** de couches :
  - PNG/JPG : carte drapée sur le relief, ou modèle d'altitude en niveaux de gris
  - GeoJSON en WGS84 ou en Lambert 93 (reprojection automatique), avec coloration et extrusion 3D selon un attribut
  - GeoTIFF : MNT ou image géoréférencée
- **Exemple intégré** : Saint-Chamond, à partir des cartes de mon rapport

## Données et méthode

| Couche | Source |
|---|---|
| Contours et informations communales | API Découpage administratif (geo.api.gouv.fr) |
| Adresses et lieux-dits | Base Adresse Nationale (api-adresse.data.gouv.fr) |
| Altitudes | IGN, RGE ALTI / BD ALTI (Géoplateforme), avec des tuiles Terrarium (SRTM) en secours |
| Orthophoto et Plan IGN | IGN, flux WMTS de la Géoplateforme |
| Cours d'eau, routes, bâti, occupation du sol | © contributeurs OpenStreetMap (API Overpass) |

Les coordonnées sont traitées en WGS84 (EPSG:4326). Les fichiers importés en Lambert 93 (EPSG:2154) ou en Web Mercator (EPSG:3857) sont reprojetés avec proj4js. Le rendu 3D utilise three.js et la lecture des GeoTIFF utilise geotiff.js.

## Limites

- **La simulation d'eau est une illustration.** Elle remplit toutes les zones situées sous une altitude donnée, sans débit, sans durée de crue ni ouvrages hydrauliques. Ce n'est ni une modélisation hydraulique ni une carte d'aléa. Le zonage réglementaire (PPRI) est disponible sur Géorisques.
- Dans l'exemple de Saint-Chamond, les altitudes sont déduites des couleurs de ma carte du bassin versant. Elles sont donc approximatives.
- La complétude des couches OpenStreetMap varie selon les communes.
- Le bâti de toute la commune n’est chargé que pour des emprises de moins de 220 km² ; au-delà (Marseille, Paris…), il se charge par quartier de 3 × 3 km. Au-delà de 20 000 bâtiments, seuls les plus grands sont affichés. Les hauteurs sont exagérées (réglables) pour rester lisibles.

## Utilisation

L'outil tient dans un seul fichier, `index.html`. Ouvrez-le dans un navigateur récent (Chrome, Firefox, Safari ou Edge). La recherche de lieux nécessite une connexion internet. L'import de fichiers et l'exemple fonctionnent sans connexion.

## Réalisation

Conçu et piloté par **Mouhamadou Moustapha Diop** à partir de son travail SIG sous QGIS : choix des données, des couches, de la méthode et des analyses. Le code a été développé avec l'aide de Claude, assistant d'IA d'Anthropic.

📄 [Rapport SIG : risques et vulnérabilités à Saint-Chamond](Rapport_SIG_Saint-Chamond.pdf) · 💼 [LinkedIn](https://www.linkedin.com/in/moustapha-diop-851a0a228/)
