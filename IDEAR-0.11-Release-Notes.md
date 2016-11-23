**Date of release**
* 11/23/2016

**Content of release**
* Interactive Data Exploration, Analysis, and Reporting (IDEAR) in R

**Released version**
* 0.11

**Where to get the release**
* [https://github.com/Azure/Azure-TDSP-Utilities/tree/master/DataScienceUtilities/DataReport-Utils](https://github.com/Azure/Azure-TDSP-Utilities/tree/master/DataScienceUtilities/DataReport-Utils )

**New features**
* Generate time features automatically (year, month, day, day of week etc.) for DataTime columns in the dataset. You need to annotate the DateTime column in yaml file with a new entry _DateTimeColumns_. For example, 
        DateTimeColumns: 
        TimeStamp: "%Y-%m-%d %H:%M:%S"  
* Auto-detect the type of generated time features (categorical or numerical)
* Visualize categorical variables in respect of factor in barplot
* Sort categorical variables by factor frequency in piechart

**Enhanced features**
* Updated the generated html report file path to make it work in R Tools for Visual Studio (RTVS)
* Unified code style

**Related releases**
* TDSP Project Template:
[https://github.com/Azure/Azure-TDSP-ProjectTemplate](https://github.com/Azure/Azure-TDSP-ProjectTemplate)
* TDSP Instructions:
[https://github.com/Azure/Microsoft-TDSP](https://github.com/Azure/Azure-TDSP-ProjectTemplate)
* TDSP AMAR Utilities 
[https://github.com/Azure/Azure-TDSP-Utilities/blob/master/DataScienceUtilities/Modeling](https://github.com/Azure/Azure-TDSP-ProjectTemplate)