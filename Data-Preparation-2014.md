### Data Preparation of 2014 WIDA/ACCESS Data

In the source code below, the data supplied by the Colorado Department of Education is a comma separated (.csv) file named ACCESS_Data_LONG_2014_06_02_2014.csv and is located in the relative folder Data/Base_Files. Following the text data being read into R, the data is cleaned up variable by variable to ensure that it matches previously established data naming conventions. 

```R
###########################################################################
###
### R Syntax for construction of 2014 Colorado ACCESS LONG data file
###
###########################################################################

### Load SGP Package

require(SGP)
require(data.table)

### Load ACCESS Data as provided by Marie
WIDA_CO_Data_LONG <- data.table(read.csv(file= 'Data/Base_Files/ACCESS_Data_LONG_2014_06_02_2014.csv', stringsAsFactors=FALSE))


####  Make all content area "READING" to conform with other WIDA state members
WIDA_CO_Data_LONG[, CONTENT_AREA := "READING"]

####  Make all ACHIEVEMENT_LEVEL values conform to same format ('L1', 'L2', ... 'L6')
WIDA_CO_Data_LONG[, ACHIEVEMENT_LEVEL := gsub("CELA ", "", WIDA_CO_Data_LONG$ACHIEVEMENT_LEVEL)]
WIDA_CO_Data_LONG[, ACHIEVEMENT_LEVEL := gsub("ACCESS ", "", WIDA_CO_Data_LONG$ACHIEVEMENT_LEVEL)]
WIDA_CO_Data_LONG[, ACHIEVEMENT_LEVEL := ordered(ACHIEVEMENT_LEVEL, labels=c('L1', 'L2', 'L3', 'L4', 'L5', 'L6', 'NO SCORE'))]

WIDA_CO_SGP@Data[which(GRADE=="K"), GRADE := "0"]

### Save results

save(WIDA_CO_Data_LONG, file="Data/WIDA_CO_Data_LONG.Rdata")
```
