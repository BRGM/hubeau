# Ré-utilisations des APIs Hub'Eau, disponibles sur GitHub ou divers blogs

## [Bibliothèque javascript Débi'Clic](https://github.com/smmareptb11/debiclic)
Débi’Clic est une nouvelle bibliothèque JavaScript qui simplifie l’accès aux données hydrologiques en temps réel. Initialement développée par le [SMMAR](https://www.smmar.fr/) pour les besoins de l’observatoire [SIGN’EAU](https://www.signeau.fr/), cette bibliothèque est désormais accessible à tous.
Cet outil est conçu pour le grand public et les collectivités.  
Il suffit d’intégrer une simple ligne de code JavaScript pour afficher :
- Une carte interactive localisant les stations de mesure.
- Une liste des stations avec les dernières données de hauteur ou débit disponibles.
- Un graphique détaillé des hauteurs ou débits pour chaque station, facilement exportable en PNG.

[Code et documentation complète](https://github.com/smmareptb11/debiclic)

## [Package R hubeau du Cran](https://cran.r-project.org/package=hubeau)
Le package R proposé par le [Comprehensive R Archive Network](https://cran.r-project.org) met à disposition des fonctions permettant d'effectuer facilement des requêtes sur les APIs hubeau. La totalité des opérations de 10 des 12 APIs disponibles actuellement sont implémentées (“Ecoulement des cours d’eau”, “Hydrométrie”, “Indicateurs des services”, “Piézométrie”, “Poisson”, “Prélèvements en eau”, “Qualité de l’eau potable”, “Qualité des nappes d’eau souterraines”, “Température des cours d’eau”).  
Les fonctions de requêtes ont la syntaxe générale suivante `get_[API]_[Operation](champ1 = valeur1, champ2 = valeur2...)`.  
Chaque fonction est documentée avec au moins un exemple d'utilisation.

L'OFB DR Normandie utilise le package pour réaliser un rapport de situation mensuelle de l'écoulement des cours d'eau des bassins versants bretons :  [Cartographie régionale du suivi des étiages (ONDE)](https://pascalirz.github.io/ONDE_bretagne_carto_mensuelle/)

## [Package python cl-hubeau](https://pypi.org/project/cl-hubeau/)
Le package python proposé par la DREAL Hauts-de-France vise à mettre à disposition des fonctions permettant d'effectuer facilement des requêtes sur les APIs hubeau.
Sont actuellement implémentées les fonctions des API "Hydrométrie" et "Piézométrie". A terme, tous les appels API d'hubeau seront implémentées.

## [GD4H : cas d’usage qualité de l'eau du robinet](https://github.com/blenzi/GD4H_eau)  
Le Green Data for Health (GD4H) est un projet inscrit dans le 4ème Plan National Santé Environnement qui a pour objectif de faciliter la mobilisation et la valorisation, par les chercheurs et les experts, des données environnementales au service de la santé-environnement.  
Un des cas d'usage identifiés est l'étude des impacts de la qualité de l'eau potable. 
GD4H_eau est une collection de notebooks qui illustrent la cartographie des données d’analyse de l’eau potable, en s'appuyant sur l'API qualité de l'eau potable de Hub'Eau.  
  
## [hubeau-api-wrapper javascript](https://github.com/christophe77/hubeau-api-wrapper)  
* Wrapper complet de toutes les API disponibles sur Hubeau.
* Ecrit en typescript et disponible sur [npmjs.com](https://www.npmjs.com/package/hubeau-api), il fonctionne aussi bien sur une appli backend nodejs qu'avec un framework frontend comme ReactJS.
* Des exemples ESM et CJS de chaque API sont disponibles sur le dépôt du wrapper et une démo d'utilisation avec React est [disponible ici](https://github.com/christophe77/hubeau-react-exemple).

## [Exploring (hydro-)geological data of France with python, by Guillaume Attard](https://guillaumeattard.com/exploring-hydro-geological-data-of-france-with-python/)  
The aim of this article is to present some of the webservices managed by the [French Geological Survey](https://www.brgm.fr/). Particularly, we are going to:  
* download and analyze boreholes information at the scale of the department of our choice: water supply wells and geothermal installations will be identified  
* map all this hydrogeological information on an interactive folium map and add the geological tiles of France  
* play with two Hubeau APIs to describe piezometric and physico-chemical characteristics of some groundwater wells: we will learn how to access and analyze hydraulic heads and groundwater quality fluctuations on the groundwater wells we want.

## [hubeau.py, script Python permettant d'interroger l'API hydrométrie de Hub'Eau, par Pierre-Alain Dorange](https://github.com/padorange/hubeau)  
Permet de suivre les mesures de hauteur des cours d'eau diffusée par l'API HubEau :  
* Télécharge les dernières mesures (API HubEau via le format json)  
* Stocke les mesures en local (via sqlite + sqlalchemy)  
* Permet de mettre des graphiques l'historique des hauteur d'eau (via matplotlib)  
* Génère une page HTML5+CSS+Javascript de suivi des stations de mesures (via ElementTree)  
* Intègre une carte des stations sur la page HTML via Leaflet et OpenStreetMap  
  
## [The underground French waters, by Campalo](https://github.com/Campalo/FrenchWaters)  
A French speaking user will discover the multitude of underground waters located over the French landscape. 
The user selects a departement, then sees a list of all the stations of measurement located in this specific departement, by clicking on one of the stations it displays the depth and altitude of the selected underground water station. 

## [k-hubeau, a Krawler based service to download data from French open portal Hub'Eau, by Kalisio](https://github.com/kalisio/k-hubeau)  
The **k-hubeau** jobs allow to scrape hydrometric data from the following api: [http://hubeau.eaufrance.fr/page/api-hydrometrie](http://hubeau.eaufrance.fr/page/api-hydrometrie).  The downloaded data are stored in a [MongoDB](https://www.mongodb.com/) database and more precisely in 2 collections:
* the `observations` collection stores the observed data:
  * the water level `H` in meter (m)
  * the water flow `Q` in cubic meter per second (m3/s)
* the `stations` collection stores the data of the stations

## [Timeseries forecasting use case: level of water, by Kalisio](https://github.com/kalisio/water-level-forecasting)  
> Based on Open Data provided by Hub'Eau and largely inspired by https://www.tensorflow.org/tutorials/structured_data/time_series  

Predicting the level of water in rivers can prove to be invaluable in areas with a high risk of flooding. While traditional methods are based primarily on physical model, another approach is emerging: artificial neural networks.  

## [Python & Hub'Eau, par Sofiyan Ifren](https://www.linkedin.com/pulse/python-hubeau-sofiyan-ifren/)  
Récupération de données de pêche électrique avec un peu de programmation en Python  

## [Leaflet & Hub'Eau, par Sofiyan Ifren](https://www.linkedin.com/pulse/leaflet-hubeau-sofiyan-ifren/?trk=related_artice_Leaflet%20%26amp%3Bamp%3Bamp%3B%20Hub%26amp%3Bamp%3B%2339%3BEau%20_article-card_title)  
Cartographie des données de pêche électrique avec Leaflet

## [Package R pour interroger les API Hub'Eau par David Dorchies et Pascal Irz](https://CRAN.R-project.org/package=hubeau)
Ce package publié sur le dépôt officiel CRAN facilite l'interrogation des API "Ecoulement des cours d’eau", "Hydrométrie", "Indicateurs des services", "Piézométrie", "Poisson", "Prélèvements en eau". Voir la documentation sur https://inrae.github.io/hubeau/

## [Logiciel pour récupérer les données hydrométriques en vue de concevoir des bulletins BSH](https://github.com/Agryos/recup-etiage)
Ce programme permet de **récupérer, analyser et visualiser** des données sur l'eau en se basant sur l'API Ecoulement des cours d'eau et l'API Hydrométrie de Hub'eau mais aussi certains donnée de MétéoFrance. Il est conçu pour les professionnels de l'hydrologie, les gestionnaires de bassin versant ou toute personne ayant besoin d'analyser des données environnementales.

Il est initialement conçu pour récupérer les données en vue de concevoir des bulletins BSH. Il permet de concevoir des visualisation rapide de n'importe quel territoire Français sur n'importe quelle échelle temporelle souhaitée.
## [Dureté de l'eau du robinet par commune, appliquée au soin capillaire](https://pariscurls.com/pages/calcaire-eau-cheveux-boucles)
Outil grand public qui affiche la dureté de l'eau distribuée dans une commune française à partir d'un code postal, et explique ce que cette dureté change au lavage des cheveux.
* Requête effectuée en direct côté navigateur sur l'API [Qualité de l'eau potable](https://hubeau.eaufrance.fr/page/api-qualite-eau-potable), opération `resultats_dis`, paramètre `TH` (titre hydrotimétrique), unité harmonisée en °f.
* Résolution du code postal vers le code INSEE de la commune via [geo.api.gouv.fr](https://geo.api.gouv.fr).
* Un tableau statique des 50 plus grandes villes complète l'outil pour les consultations sans saisie. Le jeu de données dérivé est publié sur [data.gouv.fr](https://www.data.gouv.fr/datasets/durete-de-leau-du-robinet-dans-les-50-plus-grandes-villes-francaises-th-en-degf) sous Licence Ouverte 2.0.
* Réutilisation également référencée sur [data.gouv.fr](https://www.data.gouv.fr/reuses/durete-de-leau-du-robinet-par-commune-appliquee-au-soin-capillaire).

## [Navigation Atlas, carte des rivières et canaux pour la plaisance](https://navigationatlas.com/fr/)
Carte web gratuite des rivières et canaux, qui place les stations hydrométriques de Hub'Eau à côté des écluses et des ponts. Elle s'adresse aux plaisanciers qui préparent un trajet.
* Les 3 949 stations de la carte viennent de l'API [Hydrométrie](https://hubeau.eaufrance.fr/page/api-hydrometrie). La liste a été copiée le 7 octobre 2026.
* Quand on ouvre une station, le navigateur lit la dernière hauteur d'eau avec l'opération `observations_tr` (grandeur `H`). La carte affiche cette hauteur avec la date et l'heure de la mesure.
* Exemple à ouvrir : [la Seine à Paris, station d'Austerlitz](https://navigationatlas.com/fr/?sel=gauges:F700000103&at=2.36551,48.84469,14).
* Les écluses et les ponts viennent d'autres sources, citées sur la page [Data and sources](https://navigationatlas.com/data/) (en anglais). La carte informe, elle ne remplace pas les avis à la batellerie.
