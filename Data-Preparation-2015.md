### Data Preparation of 2015 WIDA/ACCESS Data

In the source code below, the data supplied by the Colorado Department of Education is a comma separated (.csv) file named ACCESS_Data_12-15_LONG readin.csv and is located in the relative folder Data/Base_Files. Following the text data being read into R.  The data provided in 2015 did not require cleaning.  Unlike previous years, it was usable as provided. 

```R
###########################################################################
###
### R Syntax for construction of 2015 Colorado ACCESS LONG data file
###
###########################################################################

### Load SGP Package

require(SGP)
require(data.table)

### Load ACCESS Data as provided by Marie
WIDA_CO_Data_LONG <- data.table(read.csv(file= 'Data/Base_Files/ACCESS_Data_12-15_LONG readin.csv', stringsAsFactors=FALSE))

### Save results

save(WIDA_CO_Data_LONG, file="Data/WIDA_CO_Data_LONG.Rdata")
```
