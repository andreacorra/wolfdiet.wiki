**Preliminary** legend for each database table:

Fact table with information on the diet 
* [wolfdiet](#wolfdiet)

Dimension table with information on the diet study
* [diet_analysis](#diet_analysis)
* [site](#site)
* [reference](#reference)

Look up table
* [analytical_method](#analytical_method)
* [identification_method](#identification_method)
* [temporal_scale](#temporal_scale)
* [type_study](#type_study)
* [wolf_population](#wolf_population)
* [altitude_range](#altitude_range)
* [biome](#biome)
* [climate](#climate)  

For the complete structure of the database, click [here](https://github.com/andreacorra/WolfDiet/wiki/Structure)

## wolfdiet
### Fact table with information on the diet  

Name column | Key | Data types | Description
:--- | :--- | :--- | :---
`wolfdiet_id` | Primary, Foreign | integer | database identifier for the diet
`diet_analysis_id` | Foreign | integer | database identifier for type of analysis used to calculate the diet
`site_id` | Foreign | integer | database identifier for the study site
`reference_id` | Foreign | integer | database identifier for the reviewed study
`alces_alces` | | double precision | percentage of use of Alces alces (Gray, 1821)
`odocoileus_virginianus` | | double precision | percentage of use of Odocoileus virginianus (Zimmermann, 1780)
`odocoileus_hemionus` | | double precision | percentage of use of Odocoileus hemionus (Rafinesque, 1817)
... ||||
`species_n` | | double precision | percentage of use of *scientific_name_species*  
`total` | | double precision | sum of the percentages of use of each food item
`insert_timestamp` | | timestamp with tz | date and time when the record was uploaded into the database		
`update_timestamp` | | timestamp with tz | date and time when the record was updated (last time)
`note` | | text | additional information
`responsible` | | character varying | responsible for filling up the information in the database  


## diet_analysis
> Dimension table with information on the diet study  

Name column | Key | Data types | Description
:--- | :--- | :--- | :---
id | Primary, Foreign | integer | database identifier for the diet study 
source | Foreign | integer | database identifier for the source data for analysis
analytical_method | Foreign | integer | database identifier for the analytical method
identification_method | Foreign | integer | database identifier for the identification method
temporal_scale | Foreign | integer | database identifier for the temporal scale
sample_size | | integer | total number of excrements analysed in the study
surface_area | | integer | surface of the study area (in square kilometres)
sampling_period | | character varying | start and end of data collection period
time_series | | integer | number of intervals (seasons or years) used in the diet analysis
spatial_effort | | double precision | density of excrements collected in the study area
temporal_effort | | double precision | average number of excrements per interval 
type_study | Foreign | integer | database identifier for the type of study performed
doi | | text | Digital Object Identifier
link | | text | link to the article
insert_timestamp | | timestamp with tz | date and time when the record was uploaded into the database		
update_timestamp | | timestamp with tz | date and time when the record was updated (last time)
note | | text | additional information   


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