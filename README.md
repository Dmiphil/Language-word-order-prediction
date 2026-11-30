# Language-word-order-prediction
# Introduction
Authors: Karoliina Jõgi and Dmitrii Filkin
A Data science course project which will include different models trained to predict main word order in a language depending on its' language family, geographical location and syntax features. 
As students on an MA programme in linguistics, it was interesting for us to study something connected to languages. So we decided to put our academic interests in pracice and create something that can emerge as an academic tool for researchers and students to use in comparative linguistics and typology.  

# The files
"katse.xlsx" - data directly from WALS in an excel format with every feature on a separate sheet
"full_table.csv" - the data from "katse.xlsx" collected into one dataframe where 'value' and 'description' show the main word order and missing values in the other linguistic features are filled with NaN-s.
"final_table.csv" - cleaned up from "full_table.csv" for modelling, where the columns kept were 'wals code', 'latitude', 'longitude', 'value', 'families' and the 12 linguistic features and the values were reorganized into bigger groups, e.g. language families with less than 10 languages as 'Other'. [longer description TBA]

# The Analysis [TBA]
