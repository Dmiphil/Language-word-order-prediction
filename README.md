# A7 - Language-word-order-prediction
# Introduction
Authors: Dmitrii Filkin and Karoliina Jõgi

A Data science course project which will include different models trained to predict the main SOV word order in languages depending on their language family, geographical location and syntactical features. The main objective is to recognize the most important word order features for predicting the main word order and the importance of the language family and geographical location. 

As students on an MA programme in linguistics, we wanted to study something connected to languages. The benefit of this project would be that it would give a better understanding of how the order of different structures in languages work together with the main word order in these languages, e.g. whether in languages where the adjective is after the noun, the subject and object are more likely to be after the verb or is it the opposite or do the two not affect each other very much/at all. In general, this would give a better understanding of what are the constraints in how much languages can vary which gives us new understanding on how languages work in general. 

# The data files
* "katse.xlsx" - data directly from WALS in an excel format with every feature on a separate sheet
* "full_table.csv" - the data from "katse.xlsx" collected into one dataframe where 'value' and 'description' show the main word order and missing values in the other linguistic features are filled with NaN-s.
* "final_table.csv" - cleaned up from "full_table.csv" for modelling, where the columns kept were 'wals code', 'latitude', 'longitude', 'value', 'families' and the 11 linguistic features, and the predicting values were reorganized into bigger groups, e.g. language families with less than 10 languages as 'Other'.
* "Feature_reference.xlsx" - Description of what each feature and its values mean, e.g. 85A = "Order of Adposition and Noun Phrase" and 85A_1 = "Postpositions", 85A_4 = "Other = Inpositions, No adpositions".
* "A7_poster.pdf" - The poster introducing the project.

# The code files
* "IDS2026_HW07.ipynb" - Includes description of initial dataset (and some visualizations), the project's benefit and objective.
* "IDS2026_HW10.ipynb" - Includes comparison of the initial ("full_table.csv") and the prepared data ("final_table.csv"), data spliting, training of the four main models (logistic regression and random forest, both with categorical and one-hot coding), and evaluation of the models and the importance of the features, also two visualizations of the results.
* "project_code.ipynb" - Includes combining the initial data ("katse.xlsx" > "full_table.csv"), data preparation ("full_table.csv" > "final_table.csv") and some testing of the models (including additional models without the unneeded predictors).
* (Data preparation is fully in project_code file, some model and evaluation code is only in HW10 (some also in project_file), all visualizations are in the HW files and the additional models are only in the project_code file.)
