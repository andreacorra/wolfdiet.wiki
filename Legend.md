## Legend

### WolfDiet 
> Fact table with information on the diet  

Name column | Key | Data types | Description
----------- | --- | ---------- | -----------
**study_id** | Primary, Foreign | integer | database identifier for the diet study 
site_id | Foreign | integer | database identifier for the study site
Alces_alces | | double precision | percentage of use of Alces alces (scientific name for moose)
Odocoileus_virginianus | | double precision | percentage of use of Odocoileus virginianus (scientific name for white-tailed deer)
Odocoileus_hemionus | | double precision | percentage of use of Odocoileus hemionus (scientific name for black-tailed deer)
... ||||
species_n | | double precision | percentage of use of *scientific_name_species* (scientific name for the *common name species*)  
total | | double precision | sum of the percentages of use of each food item
insert_timestamp | | timestamp with tz | date and time when the record was uploaded into the database		
update_timestamp | | timestamp with tz | date and time when the record was updated (last time)
note | | text | additional information
responsible | | character varying | responsible for filling up the information in the database  




