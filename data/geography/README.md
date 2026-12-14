# OmniSeveso - Geography - révision 2

Audit et préparation : 14 décembre 2026. Application : OmniSeveso 1.1.1 (build 106).

## Fichiers

- `corrections.json` : 1 correction documentaire (CF2P à Lure). Le point retenu reste indicatif.
- `divergences.json` : 14 092 divergences non validées. Elles ne doivent jamais déplacer les marqueurs.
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
