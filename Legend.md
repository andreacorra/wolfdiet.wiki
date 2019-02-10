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

### Environmental, ecological, and socio-economic layers
* [world_biome](#world_biome)
* [world_climate](#world_climate)
* [world_countries](#world_countries) 
* [world_dem](#world_dem)
* [world_human_footprint](#world_human_footprint)
* [world_human_settlement](#world_human_settlement)

For the complete structure of the database, click [here](https://github.com/andreacorra/WolfDiet/wiki/Structure)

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
| `temporal_scale_id`        | F    | integer           | DB identifier for the temporal scale                          |
| `sample_size`              |      | integer           | total number of samples analysed in the study                 |
| `surface_area`             |      | integer           | surface of the study area (in km2)                            |
| `sampling_period`          |      | character varying | sampling duration                                             |
| `time_series`              |      | integer           | number of intervals (seasons or years) in the diet analysis   |
| `spatial_effort`           |      | double precision  | density of samples collected in the study area                |
| `temporal_effort`          |      | double precision  | average number of samples per interval                        |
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


# SiteCharacteristic
> Dimension table with information on the study site  

Name column | Key | Data types | Description
----------- | --- | ---------- | -----------
id | Primary, Foreign | integer | database identifier for the study site
study_area | | character varying | details about the location of study area
latitude | | double precision | latitude of the study area centroid (EPSG 4326)
longitude | | double precision | longitude of the study area centroid (EPSG 4326)
geom_centroid | | geometry | geometry of the study area centroid (point)
geom_area | | geometry | geometry of the study area (area)
country | | character varying | country where the study was realized
wolf_subspecies | | character varying | subspecies of Canis lupus 
wolf_population | Foreign | integer | database identifier for the wolf population
altitude_mean | | integer | average altitude in meters
altitude_range | Foreign | integer | database identifier for the altitudinal range in meters
biome | Foreign | integer | database identifier for the biome
climate | Foreign | integer | database identifier for the climate
insert_timestamp | | timestamp with tz | date and time when the record was uploaded into the database		
update_timestamp | | timestamp with tz | date and time when the record was updated (last time)
note | | text | additional information	


# source
> Dimension table with information on the source data for analysis 

Name column | Key | Data types | Description
----------- | --- | ---------- | -----------
id | Primary, Foreign | integer | database identifier for the source data for analysis
name | | character varying | name of the source data for analysis


# analytical_method
> Dimension table with information on the analytical method 

Name column | Key | Data types | Description
----------- | --- | ---------- | -----------
id | Primary, Foreign | integer | database identifier for the analytical method
name | | character varying | name of the analytical method


# identification_method
> Dimension table with information on the analytical method 

Name column | Key | Data types | Description
----------- | --- | ---------- | -----------
id | Primary, Foreign | integer | database identifier for the identification method
name | | character varying | name of the identification method


# temporal_scale
> Dimension table with information on the temporal scale

Name column | Key | Data types | Description
----------- | --- | ---------- | -----------
id | Primary, Foreign | integer | database identifier for the temporal scale
name | | character varying | name of the temporal scale


# wolf_population
> Dimension table with information on the wolf population

Name column | Key | Data types | Description
----------- | --- | ---------- | -----------
id | Primary, Foreign | integer | database identifier for the wolf population
name | | character varying | name of the wolf population


# biome
> Dimension table with information on the biome

Name column | Key | Data types | Description
----------- | --- | ---------- | -----------
id | Primary, Foreign | integer | database identifier for the biome
name | | character varying | name of the biome (derived from Terrestrial Ecoregions map)


# altitude_range
> Dimension table with information on the altitudinal range

Name column | Key | Data types | Description
----------- | --- | ---------- | -----------
id | Primary, Foreign | integer | database identifier for the altitudinal range
name | | character varying | name of the altitudinal range


# climate
> Dimension table with information on the climate

Name column | Key | Data types | Description
----------- | --- | ---------- | -----------
id | Primary, Foreign | integer | database identifier for the climate
name | | character varying | name of the climate category (derived from Koppen climate map)


# type_study
Dimension table with information on the type of study performed

Name column | Key | Data types | Description
----------- | --- | ---------- | -----------
id | Primary, Foreign | integer | database identifier for the type of study performed 
name | | character varying | name of the type of study performed (scientific paper, thesis, etc)