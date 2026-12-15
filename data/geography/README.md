# Révision 7 - 2026-12-15

Audit OSM V2 sur 14 078 divergences, extrait métropolitain Geofabrik du 14/12/2026. 27 400 positions dans le périmètre approximatif, 756 exclues. 1 589 dossiers avec indice nominatif, dont 1 151 uniquement Sirene, 323 uniquement Géorisques, 115 des deux côtés. Les noms normalisés (code 2) ne garantissent pas l’identité physique.

Une nouvelle correction indicative (Thévenod) : même SIRET et commune, concordance IGN existante, inclusion dans un polygone OSM commercial nommé et activité compatible, aucun indice nominatif concurrent exporté. Les autres candidats restent des divergences. 72 alternatives fortes sans corroboration IGN, 7 alternatives avec IGN mais usage non confirmé, 29 positions originales avec indice fort. Ces 108 dossiers sont prioritaires (certains l’étaient déjà). Total : 16 corrections, 14 077 divergences, 257 priorités 1. Les 15 anciennes corrections sont conservées. Aucune autre coordonnée modifiée. Le CSV d’audit local détaille les indices OSM ; l’application build 114 ne les affiche pas individuellement.

© OpenStreetMap contributors, ODbL 1.0 : https://www.openstreetmap.org/copyright ; extrait https://download.geofabrik.de/europe/france.html. Aucun contrôle de terrain.

# Révision 6 - 2026-12-15

Croisement local du fichier france-261214.osm.pbf (Geofabrik) avec 1 811 dossiers IGN r5. 3 548 points dans le périmètre métropolitain approximatif, 74 hors périmètre. Résultats fournis par Laurent Perrin.

12 nouvelles localisations indicatives documentées : SIRET unique, commune concordante, IGN au numéro de voie en faveur de Sirene (critères r5), point Sirene inclus dans un polygone industriel OSM, concordance nominative normalisée exacte (code 2), aucun indice nominatif concurrent retenu au point Géorisques. La normalisation supprime notamment les formes juridiques et certains termes génériques. Absence d'objet OSM non probante. Pas de contrôle individuel sur le terrain ni de garantie sur la précision du point. Les autres divergences sont conservées.

Total : 15 corrections, 14078 divergences, 154 dossiers prioritaires.

Données cartographiques : © OpenStreetMap contributors, https://www.openstreetmap.org/copyright ; licence ODbL 1.0 https://opendatacommons.org/licenses/odbl/1-0/ ; extrait Geofabrik https://download.geofabrik.de/europe/france.html. Les éléments dérivés d’OSM sont mis à disposition sous ODbL 1.0, sans modifier les licences des autres sources.

Historique des révisions antérieures (ci-dessous, chiffres historiques).

# OmniSeveso - Geography - révision 5

Audit et préparation : 14 décembre 2026. Application : OmniSeveso 1.1.1 (build 107).

## Fichiers

- `corrections.json` : 3 corrections documentaires (CF2P à Lure, Supplyweb à Démouville, Mix Buffet à Guer). Le point retenu reste indicatif.
- `divergences.json` : 14 090 divergences non validées, repriorisées en r4. Elles ne doivent jamais déplacer les marqueurs.
- `manifest.json` : révision et SHA-256 des deux fichiers JSON. Publier ce manifeste en dernier après les deux autres fichiers.

## Sources et attribution

- Géorisques / ministère chargé de l'environnement : [base nationale des installations industrielles](https://www.georisques.gouv.fr/donnees/bases-de-donnees/installations-industrielles), fichier `result.csv` fourni par l'utilisateur (136 592 enregistrements, dernière date de modification relevée : 14/12/2026).
- INSEE : [Géolocalisation des établissements du répertoire Sirene pour les études statistiques](https://www.data.gouv.fr/datasets/geolocalisation-des-etablissements-du-repertoire-sirene-pour-les-etudes-statistiques), Licence Ouverte 2.0. Fichier extrait `sirene_icpe.csv` fourni par l'utilisateur. Millésime exact de l'archive source non certifié.
- État : [API Découpage administratif](https://geo.api.gouv.fr/), centres communaux, fichier `communes.json` fourni par l'utilisateur (34 969 communes). Le centre communal n'est pas nécessairement le centre-ville.
- CF2P : [Géorisques](https://www.georisques.gouv.fr/risques/installations/donnees/details/0005901195), [Annuaire des Entreprises](https://annuaire-entreprises.data.gouv.fr/etablissement/44452613100024), [site de CF2P](https://www.cf2p.eu/contact/). Corroboration cartographique : [ancienne usine IKEA Industry France, Mapcarta / OpenStreetMap](https://mapcarta.com/fr/N4054918648) (point distinct à environ 209 m du point Sirene). Les coordonnées retenues proviennent de Sirene, pas d'OpenStreetMap. Validation documentaire, pas de visite de terrain ni de contrôle de l'emprise.

## Méthode de sélection

Conversion des coordonnées Géorisques des six projections sources en WGS84 avec pyproj (ordre X/Y explicite), jointure SIRET exacte et jointure par code INSEE, distances géodésiques WGS84. 121 982 enregistrements disposent des trois positions comparables.

21 109 candidats répondent aux critères : coordonnées géographiques exploitables, SIRET de 14 chiffres, même code commune entre les sources, `qualite_xy` Sirene = 11, distance entre les deux positions > 500 m. Le code qualité est un filtre statistique ; il ne certifie pas la localisation physique d'une installation.

Pour le référentiel distribué, sont conservés les régimes A, E et AUTRE (ou un statut Seveso), avec une position Sirene à moins de 50 km du centre communal. 7 016 candidats sont écartés par ces deux critères de diffusion. Parmi les 14 093 entrées retenues, CF2P est isolée dans les corrections documentaires. Les 14 092 autres restent des divergences. Les identifiants AIOT sont uniques, y compris après suppression des zéros initiaux. Le champ `sharedSiret` signale un SIRET associé à plusieurs AIOT dans le fichier national.

Niveau 1 : Géorisques à 25 m ou moins du centre communal et Sirene à plus de 250 m du centre (53). Niveau 2 : Géorisques à 100 m ou moins du centre communal et Sirene à plus de 250 m, hors niveau 1 (291). Niveau 3 : autres divergences retenues (13 748). Parmi les divergences : 6 499 A/E, 4 602 en exploitation et 165 Seveso ; ces catégories se recouvrent.

Une divergence ne démontre pas une erreur. Sirene peut géolocaliser l'adresse administrative, le siège ou un accès au bâtiment. Les corrections doivent être documentées individuellement. Les coordonnées d'origine sont conservées et toute modification ultérieure de l'identité ou des coordonnées d'origine doit rendre l'entrée caduque.

## Diffusion

Les fichiers contiennent uniquement les identifiants et points nécessaires à l'analyse géographique, sans nom de personne ni adresse postale. Avant chaque actualisation, vérifier les conditions de diffusion applicables et le statut des données sources ; ne pas conserver d'enregistrements retirés de la diffusion. Ne pas utiliser ce référentiel comme délimitation d'une zone d'effets ou d'une emprise industrielle.

## Révision 3 - tri documentaire et nouvelles corrections

La sélection initiale r2 reste décrite ci-dessus pour la reproductibilité historique. Deux divergences de niveau 1 sont promues en corrections documentaires après examen individuel, sans modification des coordonnées Sirene et sans certification de l’emprise :

- Supplyweb, Démouville : [Géorisques](https://www.georisques.gouv.fr/risques/installations/donnees/details/0003902095), [aménageur SHEMA](https://www.shema.fr/projets/parc-dactivites-le-clos-neuf-demouville-caen/), [entrepôt cartographié dans OpenStreetMap via Mapcarta](https://mapcarta.com/fr/W1240965617). Écart Sirene / point cartographique : environ 91 m ; déplacement indicatif : 668 m.
- Mix Buffet, Guer : [Géorisques](https://www.georisques.gouv.fr/risques/installations/donnees/details/0005503567), [site officiel, unités 1 et 2 et lien d’itinéraire](https://mixbuffet.fr/nos-sites/), [zone Val Coric Est, OpenStreetMap via Mapcarta](https://mapcarta.com/fr/W41969741). Écart Sirene / destination du lien d’itinéraire : environ 132 m ; déplacement indicatif : 2 950 m.

Les 14 090 divergences restantes sont enrichies de deux champs optionnels, compatibles avec le build 106 : `sharedOriginal` (coordonnées projetées textuellement identiques, même commune et projection, au moins deux SIRET distincts dans le CSV national) et `reviewPriority` (1 à 3). L’ancien `level` conserve son sens initial.

Règles de tri, non probabilistes : indice fort = original à 25 m ou moins du centre, alternative à plus de 250 m du centre, OU coordonnées partagées et original à 250 m ou moins du centre et alternative à plus de 250 m. Indice modéré = original à 100 m ou moins et alternative à plus de 250 m, OU coordonnées partagées et alternative à plus de 250 m. Priorité 1 = SIRET non partagé, indice fort, et Seveso ou A/E en exploitation. Priorité 2 = SIRET non partagé et (indice fort ou modéré ou Seveso), hors priorité 1. Priorité 3 = autres cas. Le partage de SIRET entraîne un contrôle d’identité physique, pas une présomption de précision.

Résultats : 154 priorité 1, 4 832 priorité 2, 9 104 priorité 3 ; 5 375 coordonnées originales partagées entre SIRET distincts ; 2 282 SIRET partagés. Ces ensembles peuvent se recouvrir. 165 divergences Seveso restent non corrigées. Les catégories ne représentent pas une probabilité d’erreur. Le code qualité 11 reste un filtre, aucune interprétation quantitative de `distance_precision` n’a été introduite faute de documentation primaire complète vérifiée.

Les métadonnées supplémentaires ne déclenchent aucun déplacement. Le seul fichier autorisant le déplacement reste `corrections.json`.

## Révision 4 - contrôle de masse IGN

Source complémentaire : géocodage de masse IGN / Géoplateforme, fichier fourni par l'utilisateur le 14/12/2026. 13 908 adresses envoyées, 13 720 résultats OK, 188 autres statuts. Scores de 0,300 à 0,892 ; aucun >= 0,90. Le seuil exploratoire 0,80 n'est pas une probabilité. Critères : statut OK, numéro de voie, même code INSEE dans les trois enregistrements, égalité textuelle de l'adresse Géorisques et du result_name IGN après normalisation accents/casse/ponctuation, SIRET non partagé, écart de score >= 0,05 avec le second résultat lorsqu'il est disponible. Distances Haversine (rayon 6371008,8 m). 2 318 résultats passent ces filtres.

1 601 positions Sirene à <=100 m de l'IGN et Géorisques à >=500 m ; 210 positions Géorisques à <=100 m et Sirene à >=500 m, sans coordonnées originales partagées. 12 279 autres. Aucun de ces résultats ne prouve l'emprise industrielle ; les sources de géocodage peuvent partager le même référentiel. 14 candidats stricts : parmi les 1 601, Sirene/IGN <=50 m, original partagé, original à <=250 m du centre, alternative à >250 m, régime A/E en exploitation, non Seveso. Ces 14 sont promus en priorité 1 ; les autres candidats Sirene sont au moins en priorité 2 ; aucune priorité antérieure n'est abaissée. Toutes les divergences et les trois corrections documentaires sont conservées. Les résultats détaillés restent dans le CSV d'audit local, non destiné à GitHub. Les coordonnées ne changent pas en r4.

Priorités r4 : 154 / 5436 / 8500. Compatible build 107 ; aucun nouveau champ requis.

## Révision 5 - restitution des preuves IGN (build 108)

Les 1 811 résultats IGN corroborants de r4 sont intégrés aux entrées correspondantes sous `ignEvidence` : `side` (sirene ou georisques), `point` WGS84 et `score`. Ils n’autorisent aucun déplacement et ne certifient pas l’emprise. Les 210 positions originales corroborées restent dans les divergences au sens de l’écart entre sources ; les 1 601 alternatives corroborées restent candidates. Les 12 279 autres entrées ne portent pas ce champ. Trois corrections et 154 priorités 1 inchangées. Aucun résultat OSM nouveau n’est intégré. Date du géocodage inchangée (14/12/2026).
