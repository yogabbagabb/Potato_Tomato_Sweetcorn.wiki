Welcome to the Potato_Tomato_Sweetcorn wiki!

Please read Terminology before reading Analysis.

*Terminology*: We have certain definitions in mind when we use otherwise ordinary words in this documentation.

*Analysis*: This is the procedure that Aahan used to perform an analysis. It explains how each file relates to other files.

***Please Note (as of 10/22/18):*** This directory now performs crop analysis from one directory as opposed to from three different directories (if you look at older commits of this project, then you will see that we had three directories: Potato, Tomato and Sweetcorn). How is this done? Inside the src/ directory is a text file called csvNameFile.txt -- this directory lists in this format:

Name of CSV file containing data for a particular crop.

The name of the crop.

======

For example:

potatoes_model_data_2016.csv

potato


These fields are parsed by various analysis files to identify the crop and data resource needed
for some operation. Thus, if you change these fields to refer to the name of any other crop and any other corresponding csv located in dataFiles/ then you will enable all but one piece of code to perform relevant analysis related to that newly specified crop. 

Why is one piece of code not affected the change? You will additionally have to configure crop_model_in_R.R in predictionCode/ to use details of a particular crop. The additional specifications are explained by searching for tye keyword "CROP PARAMETER" inside the file. There will be, at most, 4 changes that you will have to make in code immediately following this keyword, in order to make the code applicable to a particular crop.
