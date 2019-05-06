**Preliminary** legend for each database table:

### Fact table
* [wolfdiet](#wolfdiet)

### Dimension tables
* [diet_analysis](#diet_analysis)
* [reference](#reference)
* [site](#site)

### Look up tables
* [lu_source](#lu_source)
* [lu_analytical_method](#lu_analytical_method)
* [lu_identification_method](#lu_identification_method)
* [lu_temporal_scale](#lu_temporal_scale)
* [lu_type_study](#lu_type_study)
* [lu_altitude_range](#lu_altitude_range)
* [lu_wolf_population](#lu_wolf_population)

### Environmental and socio-economic layers
* [world_biome_id](#world_biome)
* [world_climate_id](#world_climate)
* [world_countries](#world_countries) 
* [world_dem](#world_dem)
* [world_human_footprint](#world_human_footprint)
* [world_human_settlement](#world_human_settlement)

### species data and distribution range layers
* [canis_lupus_distribution](#canis_lupus_distribution)
* [alces_alces_distribution](#alces_alces_distribution)
* [species_n_distribution](#species_n_distribution)
* [wolf_weights](#wolf_weights)
* [species_weights](#species_weights)

For the complete structure of the database, click [here](https://github.com/andreacorra/WolfDiet/wiki/Structure).  
**EXTRA**: To format the Markdown tables for easier reading, I have used this useful [source](https://github.com/alanwsmith/markdown_table_formatter) through this very handy web [interface](http://markdowntable.com/).

## wolfdiet
### Fact table with information on the diet

| Name column              | Key  | Data types        | Description                                                    |
| :------------------------| :----| :-----------------| :--------------------------------------------------------------|
| `wolfdiet_id`            | P, F | integer           | DB identifier for the diet                                     |
| `diet_analysis_id`       | F    | integer           | DB identifier for type of analysis used to calculate the diet  |
| `site_id`                | F    | integer           | DB identifier for the study site                               |
| `alces_alces`            |      | double precision  | percentage of use of Alces alces (Gray, 1821)                  |
| `odocoileus_virginianus` |      | double precision  | percentage of use of Odocoileus virginianus (Zimmermann, 1780) |
| `odocoileus_hemionus`    |      | double precision  | percentage of use of Odocoileus hemionus (Rafinesque, 1817)    |
| ...                      |      |                   |                                                                |
| `species_n`              |      | double precision  | percentage of use of *scientific_name_species*                 |
| `total`                  |      | double precision  | sum of percentages of use of all food items                    |
| `insert_timestamp`       |      | timestamp with tz | date and time when the record was uploaded into the database   |
| `update_timestamp`       |      | timestamp with tz | date and time when the record was updated (last time)          |
| `note`                   |      | text              | additional information                                         |
| `responsible`            |      | character varying | responsible for filling up the information in the database     |
| `reference_id`           | F    | integer           | DB identifier for the reviewed study                           |


## diet_analysis
### Dimension table with information on analysis used to calculate the diet  

| Name column                | Key  | Data types        | Description                                                   |
|  :-------------------------|  :---|  :----------------|  :------------------------------------------------------------|
| `diet_analysis_id`         | P, F | integer           | DB identifier for type of analysis used to calculate the diet |
| `source_id`                | F    | integer           | DB identifier for type of samples used in the analyses        |
| `analytical_method_id`     | F    | integer           | DB identifier for the analytical method                       |
| `identification_method_id` | F    | integer           | DB identifier for the identification method                   |
| `derived_diet`             |      | Boolean           | if TRUE, diet calculated using raw data in the article        |
| `temporal_scale_id`        | F    | integer           | DB identifier for the temporal scale                          |
| `sample_size`              |      | integer           | total number of samples analysed in the study                 |
| `surface_area`             |      | integer           | surface of the study area (in km2)                            |
| `sampling_period`          |      | character varying | sampling duration                                             |
| `time_series`              |      | integer           | number of intervals (seasons or years) in the diet analysis   |
| `spatial_effort`           |      | double precision  | density of samples collected in the study area                |
| `temporal_effort`          |      | double precision  | average number of samples per interval                        |
| `total_effort`             |      | integer           | number of months in which the sampling was carried out        |
| `insert_timestamp`         |      | timestamp with tz | date and time when the record was uploaded into the database  |
| `update_timestamp`         |      | timestamp with tz | date and time when the record was updated (last time)         |
| `note`                     |      | text              | additional information                                        |


## reference
### Dimension table with information on the reviewed study

| Name column         | Key  | Data types        | Description                                                   |
|  :------------------|  :---|  :----------------|  :------------------------------------------------------------|
| `reference_id`      | P, F | integer           | DB identifier for the reviewed study                          |
| `publication_year`  |      | integer           | year of publication                                           |
| `type_study_id`     | F    | integer           | DB identifier for the type of study performed                 |
| `original_language` |      | character varying | original language of the study                                |
| `doi`               |      | text              | Digital Object Identifier                                     |
| `link`              |      | text              | link to the article                                           |
| `insert_timestamp`  |      | timestamp with tz | date and time when the record was uploaded into the database  |
| `update_timestamp`  |      | timestamp with tz | date and time when the record was updated (last time)         |
| `note`              |      | text              | additional information                                        |


## site
### Dimension table with information on the study site  

| Name column                | Key  | Data types        | Description                                                  |
| :--------------------------| :----| :-----------------| :------------------------------------------------------------|
| `site_id`                  | P, F | integer           | DB identifier for the study site                             |
| `world_country_id`         | F    | integer           | DB identifier for the country                                |
| `wolf_population_id`       | F    | integer           | DB identifier for the wolf population                        |
| `wolf_subspecies`          | F    | character varying | subspecies of Canis lupus                                    |
| `study_area`               |      | character varying | location of study area                                       |
| `pack`                     |      | character varying | name of the wolf pack                                        |
| `geom_centroid`            |      | geometry          | geometry of the study area centroid (point)                  |
| `geom_area`                |      | geometry          | geometry of the study area (area)                            |
| `latitude`                 |      | double precision  | latitude of the study area centroid (EPSG 4326)              |
| `longitude`                |      | double precision  | longitude of the study area centroid (EPSG 4326)             |
| `altitude_range_id`        | F    | integer           | DB identifier for the altitudinal range in meters            |
| `world_dem`                | F    | integer           | altitude in meters                                           |
| `world_biome_id`           | F    | integer           | DB identifier for the biome                                  |
| `world_climate_id`         | F    | integer           | DB identifier for the climate                                |
| `world_human_settlement`   | F    | integer           | Global Human Settlement Layer                                |
| `world_human_footprint`    | F    | integer           | Global Human Footprint                                       |
| `canis_lupus_distribution` | F    | integer           | distribution of Canis lupus by the IUCN Red List             |
| `alces_alces_distribution` | F    | integer           | distribution of Alces alces by the IUCN Red List             |
| `species_n_distribution`   | F    | integer           | distribution of _species n_ by the IUCN Red List             |
| `insert_timestamp`         |      | timestamp with tz | date and time when the record was uploaded into the database |
| `update_timestamp`         |      | timestamp with tz | date and time when the record was updated (last time)        |
| `note`                     |      | text              | additional information                                       |


## lu_source
### Look up table with information on the type of samples used in the analyses

| Name column          | Key | Data types        | Description                                             |
| :--------------------| :---| :-----------------| :-------------------------------------------------------|
| `source_id`          | P   | integer           | DB identifier for type of samples used in the analyses  |
| `source_description` |     | character varying | description of the type of samples used in the analyses |


## lu_analytical_method
### Look up table with information on the analytical method 

| Name column                     | Key | Data types        | Description                             |
| :-------------------------------| :---| :-----------------| :---------------------------------------|
| `analytical_method_id`          | P   | integer           | DB identifier for the analytical method |
| `analytical_method_description` |     | character varying | description of the analytical method    |


## lu_identification_method
### Look up table with information on the identification method

| Name column                         | Key | Data types        | Description                                 |
| :-----------------------------------| :---| :-----------------| :-------------------------------------------|
| `identification_method_id`          | P   | integer           | DB identifier for the identification method |
| `identification_method_description` |     | character varying | description of the identification method    |


## lu_temporal_scale
### Look up table with information on the temporal scale

| Name column                  | Key | Data types        | Description                          |
| :----------------------------| :---| :-----------------| :------------------------------------|
| `temporal_scale_id`          | P   | integer           | DB identifier for the temporal scale |
| `temporal_scale_description` |     | character varying | description of the temporal scale    |


## lu_type_study
### Look up table with the information on the type of study performed

| Name column              | Key | Data types        | Description                                   |
| :------------------------| :---| :-----------------| :---------------------------------------------|
| `type_study_id`          | P   | integer           | DB identifier for the type of study performed |
| `type_study_description` |     | character varying | description of type of study performed (scientific paper, thesis, etc)   |


## lu_wolf_population
### Look up table with information on the wolf population

| Name column                   | Key | Data types        | Description                           |
| :-----------------------------| :---| :-----------------| :-------------------------------------|
| `wolf_population_id`          | P   | integer           | DB identifier for the wolf population |
| `wolf_population_description` |     | character varying | description of the wolf population    |


## lu_altitude_range
### Look up table with information on the altitudinal range

| Name column                  | Key | Data types        | Description                                       |
| :----------------------------| :---| :-----------------| :-------------------------------------------------|
| `altitude_range_id`          | P   | integer           | DB identifier for the altitudinal range in meters |
| `altitude_range_description` |     | character varying | description of the altitudinal range in meters    |


## world_countries
### Geographic layer of the world's country

| Name column                   | Key | Data types        | Description                         |
| :-----------------------------| :---| :-----------------| :-----------------------------------|
| `world_countries_id`          | P   | integer           | DB identifier for the country       |
| `world_countries_description` |     | character varying | description of the country          |
| `iso`                         |     | integer           | ISO code for the country            |
| `continent`                   |     | character varying | description of the continent        |
| `geom`                        |     | geometry          | geometry of the country (area)      |
| `filename`                    |     | text              | identifying name given to the layer |


## world_dem
### Geographic layer of the world's Digital elevation model

| Name column | Key | Data types | Description                         |
| :-----------| :---| :----------| :-----------------------------------|
| `world_dem` | P   | integer    | altitude in meters                  |
| `rast`      |     | raster     | raster file                         |
| `filename`  |     | text       | identifying name given to the layer |


## world_biome_id
### Geographic layer of the biome

| Name column               | Key | Data types        | Description                                             |
| :-------------------------| :---| :-----------------| :-------------------------------------------------------|
| `world_biome_id`          | P   | integer           | DB identifier for the biome                             |
| `world_biome_description` |     | character varying | description of the biome (from Terrestrial Ecoregions)  |
| `eco_code`                |     | integer           | Ecoregion Code as defined by WWF                        |
| `geom`                    |     | geometry          | geometry of the biome (area)                            |
| `filename`                |     | text              | identifying name given to the layer                     |


## world_climate_id
### Geographic layer of the climate
| Name column                 | Key | Data types        | Description                         |
| :---------------------------| :---| :-----------------| :-----------------------------------|
| `world_climate_id`          | P   | integer           | DB identifier for the climate       |
| `world_climate_description` |     | character varying | description of the climate type     |
| `keppen_code`               |     | integer           | Köppen climate classification       |
| `geom`                      |     | geometry          | geometry of the climate (area)      |
| `filename`                  |     | text              | identifying name given to the layer |


## world_human_settlement
### Geographic layer of the world's human settlement

| Name column              | Key | Data types | Description                         |
| :------------------------| :---| :----------| :-----------------------------------|
| `world_human_settlement` | P   | integer    | Global Human Settlement             |
| `rast`                   |     | raster     | raster file                         |
| `filename`               |     | text       | identifying name given to the layer |


## world_human_footprint
### Geographic layer of the world's human footprint index

| Name column              | Key | Data types | Description                         |
| :------------------------| :---| :----------| :-----------------------------------|
| `world_human_footprint`  | P   | integer    | Global Human Footprint              |
| `rast`                   |     | raster     | raster file                         |
| `filename`               |     | text       | identifying name given to the layer |


## canis_lupus_distribution
### Geographic layer of the world's Canis lupus distribution

| Name column                 | Key | Data types | Description                                      |
| :---------------------------| :---| :----------| :------------------------------------------------|
| `canis_lupus_distribution`  | P   | integer    | distribution of Canis lupus by the IUCN Red List |
| `rast`                      |     | raster     | raster file                                      |
| `filename`                  |     | text       | identifying name given to the layer              |


## alces_alces_distribution
### Geographic layer of the world's Alces alces distribution

| Name column                 | Key | Data types | Description                                      |
| :---------------------------| :---| :----------| :------------------------------------------------|
| `alces_alces_distribution`  | P   | integer    | distribution of Alces alces by the IUCN Red List |
| `rast`                      |     | raster     | raster file                                      |
| `filename`                  |     | text       | identifying name given to the layer              |


## species_n_distribution
### Geographic layer of the world's n species distribution

| Name column                 | Key | Data types | Description                                      |
| :---------------------------| :---| :----------| :------------------------------------------------|
| `species_n_distribution`    | P   | integer    | distribution of _species n_ by the IUCN Red List |
| `rast`                      |     | raster     | raster file                                      |
| `filename`                  |     | text       | identifying name given to the layer              |


## wolf_weights
### Average adult body sizes of wolf subspecies 

| Name column                 | Key | Data types        | Description                               |
| :---------------------------| :---| :-----------------| :-----------------------------------------|
| `wolf_subspecies`           | P   | character varying | subspecies of Canis lupus                 |
| `average_weight`            |     | integer           | average adult body sizes                  |


## species_weights
### Average adult body sizes of wolf subspecies 

| Name column                 | Key | Data types        | Description                               |
| :---------------------------| :---| :-----------------| :-----------------------------------------|
| `species`                   | P   | character varying | species name                              |
| `common_name`               |     | character varying | common name                               |
| `average_weight`            |     | integer           | average adult body sizes                  |