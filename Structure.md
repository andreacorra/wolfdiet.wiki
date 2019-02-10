The _preliminary_ structure of the database is visualized using the functions in [datamodelr](https://github.com/bergant/datamodelr) and [DiagrammeR](https://github.com/rich-iannone/DiagrammeR). A detailed [legend](https://github.com/andreacorra/WolfDiet/wiki/Legend) is also available in the wiki page.  

![ERD table](https://github.com/andreacorra/WolfDiet/blob/master/ERD_schema_large.png)  

Hereafter, the script used to generate the entity relationship diagram (ERD) table:
```r
library(datamodelr)
library(DiagrammeR)
library(dplyr)


## Fact table // main
wolfdiet <- data.frame(
  wolfdiet_id = NA,
  diet_analysis_id = NA,
  site_id = NA,
  alces_alces = NA,
  odocoileus_virginianus = NA,
  odocoileus_hemionus = NA,
  species_n = NA,
  total = NA,
  insert_timestamp = NA,
  update_timestamp = NA,
  note = NA,
  responsible = NA,
  reference_id = NA
)

## Primary dimension tables // main
diet_analysis <- data.frame(
  diet_analysis_id = NA,	
  source_id = NA,
  analytical_method_id = NA,
  identification_method_id = NA,
  temporal_scale_id = NA,
  sample_size = NA,
  surface_area = NA,
  sampling_period = NA,
  time_series = NA,
  spatial_effort = NA,
  temporal_effort = NA,
  insert_timestamp = NA,
  update_timestamp = NA,
  note = NA
)

site <- data.frame(
  site_id = NA,
  world_countries_id = NA,
  wolf_population_id = NA,
  wolf_subspecies = NA,
  study_area = NA,
  pack = NA, ##NEW
  geom_centroid = NA,
  geom_area = NA,
  latitude = NA,
  longitude = NA,
  altitude_range_id = NA,
  world_dem_id = NA,
  world_biome_id = NA,
  world_climate_id = NA,
  world_human_settlment_id = NA,
  world_human_footprint_id = NA,
  canis_lupus_distribution_id = NA,
  alces_alces_distribution_id = NA,
  odocoileus_virginianus_distribution_id = NA,
  odocoileus_hemionus_distribution_id = NA,
  species_n_distribution_id = NA,
  insert_timestamp = NA,
  update_timestamp = NA,
  note = NA
)

reference <- data.frame(
  reference_id = NA,
  publication_year = NA,
  type_study_id = NA,
  original_language = NA,
  doi = NA,
  link = NA,
  insert_timestamp = NA,
  update_timestamp = NA,
  note = NA
)

## Secondary dimension tables // look up table 
lu_source <- data.frame(
  source_id = NA,
  source_description = NA
)

lu_analytical_method <- data.frame(
  analytical_method_id = NA,
  analytical_method_description = NA
)

lu_identification_method <- data.frame(
  identification_method_id = NA,
  identification_method_description = NA
)

lu_temporal_scale <- data.frame(
  temporal_scale_id = NA,
  temporal_scale_description = NA
)

lu_type_study <- data.frame(
  type_study_id = NA,
  type_study_description = NA
)

lu_wolf_population <- data.frame(
  wolf_population_id = NA,
  wolf_population_description = NA
)

lu_altitude_range <- data.frame(
  altitude_range_id = NA,
  altitude_range_description = NA
)

## Environmental and species range tables // env_data
world_countries <- data.frame( # definition of columns to do
  world_countries_id = NA,
  world_countries_description = NA,
  iso = NA,
  continent = NA,
  geom = NA,
  filename = NA
)

world_dem <- data.frame( # definition of columns to do
  world_dem_id = NA,
  rast = NA,
  filename = NA
)

world_biome <- data.frame( # definition of columns to do
  world_biome_id = NA,
  world_biome_description = NA,
  eco_code = NA,
  geom = NA,
  filename = NA
)

world_climate <- data.frame( # definition of columns to do
  world_climate_id = NA,
  world_climate_description = NA,
  koppen_code = NA,
  geom = NA,
  filename = NA
)

world_human_settlment <- data.frame( # definition of columns to do
  world_human_settlment_id = NA,
  world_human_settlment_description = NA,
  geom = NA,
  filename = NA
)

world_human_footprint <- data.frame( # definition of columns to do
  world_human_footprint_id = NA,
  world_human_footprint_description = NA,
  geom = NA,
  filename = NA
)

canis_lupus_distribution <- data.frame( # definition of columns to do
  canis_lupus_distribution_id = NA,
  rast = NA,
  filename = NA
)

alces_alces_distribution <- data.frame( # definition of columns to do
  alces_alces_distribution_id = NA,
  rast = NA,
  filename = NA
)

odocoileus_virginianus_distribution <- data.frame( # definition of columns to do
  odocoileus_virginianus_distribution_id = NA,
  rast = NA,
  filename = NA
)

odocoileus_hemionus_distribution <- data.frame( # definition of columns to do
  odocoileus_hemionus_distribution_id = NA,
  rast = NA,
  filename = NA
)

species_n_distribution <- data.frame( # definition of columns to do
  species_n_distribution_id = NA,
  rast = NA,
  filename = NA
)




## Create data model object from R data frames
dm_f <- dm_from_data_frames(
  wolfdiet,
  diet_analysis,
  site,
  reference,
  lu_source,
  lu_analytical_method,
  lu_identification_method,
  lu_temporal_scale,
  lu_type_study,
  lu_wolf_population,
  lu_altitude_range,
  world_countries,
  world_dem,
  world_biome,
  world_climate,
  world_human_settlment,
  world_human_footprint,
  canis_lupus_distribution,
  alces_alces_distribution,
  odocoileus_virginianus_distribution,
  odocoileus_hemionus_distribution,
  species_n_distribution
)


## Set column as a primary keys
dm_f <- dm_f %>%
  dm_set_key("wolfdiet", "wolfdiet_id") %>%
  dm_set_key("diet_analysis", "diet_analysis_id") %>%
  dm_set_key("site", "site_id") %>%
  dm_set_key("reference", "reference_id") %>%
  dm_set_key("lu_source", "source_id") %>%
  dm_set_key("lu_analytical_method", "analytical_method_id") %>%
  dm_set_key("lu_identification_method", "identification_method_id") %>%
  dm_set_key("lu_temporal_scale", "temporal_scale_id") %>%
  dm_set_key("lu_type_study", "type_study_id") %>%
  dm_set_key("lu_wolf_population", "wolf_population_id") %>%
  dm_set_key("lu_altitude_range", "altitude_range_id") %>%
  dm_set_key("world_countries", "world_countries_id") %>%
  dm_set_key("world_dem", "world_dem_id") %>%
  dm_set_key("world_biome", "world_biome_id") %>%
  dm_set_key("world_climate", "world_climate_id") %>%
  dm_set_key("world_human_settlment", "world_human_settlment_id") %>%
  dm_set_key("world_human_footprint", "world_human_footprint_id") %>%
  dm_set_key("canis_lupus_distribution", "canis_lupus_distribution_id") %>%
  dm_set_key("alces_alces_distribution", "alces_alces_distribution_id") %>%
  dm_set_key("odocoileus_virginianus_distribution", "odocoileus_virginianus_distribution_id") %>%
  dm_set_key("odocoileus_hemionus_distribution", "odocoileus_hemionus_distribution_id") %>%
  dm_set_key("species_n_distribution", "species_n_distribution_id")



## Adds references defined with logical expressions from data frames
dm_f <- dm_f %>%
  dm_add_references(
    wolfdiet$diet_analysis_id == diet_analysis$diet_analysis_id,
    wolfdiet$site_id  == site$site_id,
    wolfdiet$reference_id == reference$reference_id,
    diet_analysis$source_id == lu_source$source_id,
    diet_analysis$analytical_method_id == lu_analytical_method$analytical_method_id,
    diet_analysis$identification_method_id == lu_identification_method$identification_method_id,
    diet_analysis$temporal_scale_id == lu_temporal_scale$temporal_scale_id,
    diet_analysis$type_study_id == lu_type_study$type_study_id,
    site$wolf_population_id == lu_wolf_population$wolf_population_id,
    site$altitude_range_id == lu_altitude_range$altitude_range_id,
    site$world_countries_id == world_countries$world_countries_id,
    site$world_dem_id == world_dem$world_dem_id,
    site$world_biome_id == world_biome$world_biome_id,
    site$world_climate_id == world_climate$world_climate_id,
    site$world_human_settlment_id == world_human_settlment$world_human_settlment_id,
    site$world_human_footprint_id == world_human_footprint$world_human_footprint_id,
    site$canis_lupus_distribution_id == canis_lupus_distribution$canis_lupus_distribution_id,
    site$alces_alces_distribution_id == alces_alces_distribution$alces_alces_distribution_id,
    site$odocoileus_virginianus_distribution_id == odocoileus_virginianus_distribution$odocoileus_virginianus_distribution_id,
    site$odocoileus_hemionus_distribution_id == odocoileus_hemionus_distribution$odocoileus_hemionus_distribution_id,
    site$species_n_distribution_id == species_n_distribution$species_n_distribution_id,
    reference$type_study_id == lu_type_study$type_study_id
  )


## Set tables' display in a data model
display_col <- list(
  accent1 = c("wolfdiet"),
  accent2 = c("diet_analysis", "site", "reference"),
  accent3 = c(
    "lu_source",
    "lu_analytical_method",
    "lu_identification_method",
    "lu_temporal_scale",
    "lu_type_study",
    "lu_wolf_population",
    "lu_altitude_range"
    ),
  accent4 = c(
    "world_countries",
    "world_dem",
    "world_biome",
    "world_climate",
    "world_human_settlment",
    "world_human_footprint",
    "canis_lupus_distribution",
    "alces_alces_distribution",
    "odocoileus_virginianus_distribution",
    "odocoileus_hemionus_distribution",
    "species_n_distribution"
  )
)

dm_f <- dm_set_display(dm_f, display_col)


## Set table segment
table_segments <- list(
  main = c("wolfdiet", "diet_analysis", "site", "reference"),
  lu_tables = c("lu_source",
                "lu_analytical_method",
                "lu_identification_method",
                "lu_temporal_scale",
                "lu_type_study",
                "lu_wolf_population",
                "lu_altitude_range"
                ),
  env_data = c("world_countries",
               "world_dem",
               "world_biome",
               "world_climate",
               "world_human_settlment",
               "world_human_footprint",
               "canis_lupus_distribution",
               "alces_alces_distribution",
               "odocoileus_virginianus_distribution",
               "odocoileus_hemionus_distribution",
               "species_n_distribution")
)

dm_f <- dm_set_segment(dm_f, table_segments)


## Create a graph object from data model object
graph <-
  dm_create_graph(dm_f,
                  rankdir = "RL", # rankdir=TB|RL|BT
                  col_attr = c("column"),
                  view_type = "all",
                  edge_attrs = "dir = both, arrowtail = crow, arrowhead = odiamond")


## Finally, the graph is rendered
dm_render_graph(graph)
```