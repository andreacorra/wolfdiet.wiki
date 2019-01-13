The _preliminary_ structure of the database is visualized using the functions in [datamodelr](https://github.com/bergant/datamodelr) and [DiagrammeR](https://github.com/rich-iannone/DiagrammeR). A detailed [legend](https://github.com/andreacorra/WolfDiet/wiki/Legend) is also available in the wiki page.  

![ERD table](https://github.com/andreacorra/WolfDiet/blob/master/ERD_table.PNG)  

Hereafter, the script used to generate the entity relationship diagram (ERD) table:
```r
library(datamodelr)
library(DiagrammeR)
library(dplyr)


## Fact table
WolfDiet <- data.frame(
  study_id = NA,
  site_id = NA,
  Alces_alces = NA,
  Odocoileus_virginianus = NA,
  Odocoileus_hemionus = NA,
  species_n = NA,
  total = NA,
  insert_timestamp = NA,
  update_timestamp = NA,
  note = NA,
  responsible = NA
)

## Primary dimension tables
DietStudy <- data.frame(
  id = NA,	
  source = NA,
  analytical_method = NA,
  identification_method = NA,
  temporal_scale = NA,
  sample_size = NA,
  surface_area = NA,
  sampling_period = NA,
  time_series = NA,
  spatial_effort = NA,
  temporal_effort = NA,
  type_study = NA,
  DOI = NA,
  link = NA,
  insert_timestamp = NA,
  update_timestamp = NA,
  note = NA
)

SiteCharacteristic <- data.frame(
  id = NA,
  study_area = NA,
  latitude = NA,
  longitude = NA,
  geom_centroid = NA,
  geom_area = NA,
  country = NA,
  wolf_subspecies = NA,
  wolf_population = NA,
  altitude_mean = NA,
  altitude_range = NA,
  biome = NA,
  climate = NA,
  insert_timestamp = NA,
  update_timestamp = NA,
  note = NA
)
  
## Secondary dimension tables (aka 'look up' tables)  
  source <- data.frame(
    id = NA,
    name = NA
  )

  analytical_method <- data.frame(
    id = NA,
    name = NA
  )
  
  identification_method <- data.frame(
    id = NA,
    name = NA
  )
  
  temporal_scale <- data.frame(
    id = NA,
    name = NA
  )
  
  type_study <- data.frame(
    id = NA,
    name = NA
  )
  
  wolf_population <- data.frame(
    id = NA,
    name = NA
  )
  
  altitude_range <- data.frame(
    id = NA,
    name = NA
  )
  
  biome <- data.frame(
    id = NA,
    name = NA
  )
  
  climate <- data.frame(
    id = NA,
    name = NA
  )

  
## Create data model object from R data frames
dm_f <- dm_from_data_frames(WolfDiet, DietStudy, SiteCharacteristic,
                            source, analytical_method, identification_method, temporal_scale,
                            type_study, wolf_population, altitude_range, biome, climate)


## Set column as a primary keys
dm_f <- dm_f %>%
  dm_set_key("WolfDiet", "study_id") %>%
  dm_set_key("DietStudy", "id") %>%
  dm_set_key("SiteCharacteristic", "id") %>%
  dm_set_key("source", "id") %>%
  dm_set_key("analytical_method", "id") %>%
  dm_set_key("identification_method", "id") %>%
  dm_set_key("temporal_scale", "id") %>%
  dm_set_key("type_study", "id") %>%
  dm_set_key("wolf_population", "id") %>%
  dm_set_key("altitude_range", "id") %>%
  dm_set_key("biome", "id") %>%
  dm_set_key("climate", "id")


## Adds references defined with logical expressions from data frames
dm_f <- dm_f %>%
  dm_add_references(
    WolfDiet$study_id == DietStudy$id,
    WolfDiet$site_id  == SiteCharacteristic$id,
    DietStudy$source == source$id,
    DietStudy$analytical_method == analytical_method$id,
    DietStudy$identification_method == identification_method$id,
    DietStudy$temporal_scale == temporal_scale$id,
    DietStudy$type_study == type_study$id,
    SiteCharacteristic$wolf_population == wolf_population$id,
    SiteCharacteristic$altitude_range == altitude_range$id,
    SiteCharacteristic$biome == biome$id,
    SiteCharacteristic$climate == climate$id
  )


## Set tables' display in a data model
display_col <- list(
  accent1 = c("WolfDiet"),
  accent2 = c("DietStudy", "SiteCharacteristic"),
  accent3 = c("source", "analytical_method", "identification_method", "temporal_scale",
              "type_study", "wolf_population", "altitude_range", "biome", "climate")
)

dm_f <- dm_set_display(dm_f, display_col)


## Create a graph object from data model object
graph <-
  dm_create_graph(dm_f,
                  rankdir = "RL",
                  col_attr = c("column"),
                  view_type = "all",
                  edge_attrs = "dir = both, arrowtail = crow, arrowhead = odiamond")


## Finally, the graph is rendered
dm_render_graph(graph)
```