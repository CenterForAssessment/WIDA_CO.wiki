### 2015 SGP Analyses

For the 2015 WIDA/ACCESS SGP analyses, we are recreating analyses done in 2014 and analyzing 2015 data for the first time using the [```analyzeSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/analyzeSGP.R) function. 
The source code can be copied and pasted into R or executed using the R ```source``` command. Note that the paths associated with the data being loaded might have to be adjusted based upon how 
your folders are set up. 

In this analysis, [```analyzeSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/analyzeSGP.R) takes the WIDA/ACCESS_SGP object containing all data and analyses both 2014 and 2015.


```R
###########################################################
###
### WIDA/ACCESS SGP Analysis for 2015
###
###########################################################

### Load SGP Package

require(SGP)


### Load 2015 data

load("Data/WIDA/WIDA_CO_Data_LONG.Rdata")

### Produce 2014 and 2015 SGPs

WIDA_CO_SGP <- abcSGP(
	sgp_object = WIDA_CO_Data_LONG, state="WIDA_CO",
	steps=c("prepareSGP", "analyzeSGP", "combineSGP", "summarizeSGP", "outputSGP"),
	years=c("2014", "2015"),
	sgp.percentiles.baseline = FALSE,
	sgp.projections.baseline = FALSE,
	sgp.projections.lagged.baseline = FALSE,
	sgp.target.scale.scores=TRUE,
	simulate.sgps=FALSE,
	outputSGP.output.type=c("LONG_Data", "LONG_FINAL_YEAR_Data"),
	parallel.config=list(BACKEND="PARALLEL", 
		WORKERS=list(
			PERCENTILES=12, PROJECTIONS=12, LAGGED_PROJECTIONS=12, 
			SGP_SCALE_SCORE_TARGETS=12, SUMMARY=12)))


### Save results

save(WIDA_CO_SGP, file="Data/WIDA_CO_SGP.Rdata")

```

Running this analysis will internally run the five steps mentioned earlier by performing the following:

1. [```prepareSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/prepareSGP.R) Combines the 2015 LONG data file with the existing longitudinal LONG file in *WIDA/ACCESS_SGP@Data* and run checks associated with `prepareSGP` on merge result.
2. [```analyzeSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/analyzeSGP.R) Performs 2015 SGP analyses including student growth percentiles, baseline student growth percentiles, student growth projections, baseline student growth projections, lagged 
student growth projections, lagged baseline student growth projections. 
3. [```combineSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/combineSGP.R) Merges results from 2015 analyses back into the master longitudinal record, *WIDA/ACCESS_SGP@Data*, and calculates/creates scale scores associated with SGP targets.
4. [```summarizeSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/summarizeSGP.R) Saves previous summaries to hard disk, *WIDA/ACCESS_SGP@Summary*, as *WIDA/ACCESS_SGP_Summary_2012.Rdata* and calculates new summaries for the current year.
5. [```outputSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/outputSGP.R) Exports data in multiple formats: 
  * *WIDA/ACCESS_SGP_Data_LONG.txt.zip* a pipe delimited copy of *WIDA/ACCESS_SGP@Data*, the complete master longitudinal record.
  * *WIDA/ACCESS_SGP_Data_LONG_2015.txt.zip* a pipe delimited copy of the 2015 longitudinal record subsetted from *WIDA/ACCESS_SGP@Data*.
  * *WIDA/ACCESS_SGPData_WIDE.txt.zip* a pipe delimited WIDE version of the master longitudinal record, *WIDA/ACCESS_SGP@Data*.
  * *WIDA/ACCESS_SGP_INSTRUCTOR_Data.txt.zip* a pipe delimited LONG version of the INSTRUCTOR_NUMBER file merged with the master longitudinal data record.

### Produce the Individual Student Reports (ISRs)

The sixth step of SGP analyses is the "visualization" step.  This step is run externally from the `abcSGP` function because the Individual Student Reports (ISRs) are the only visualizations needed for the WIDA/ACCESS analyses. The following code produces the 2015 ISRs.  These reports are limited to show only the past three years of test scores, which therefore also limits the growth displayed to two years.

```R

visualizeSGP(
	WIDA_CO_SGP,# state="WIDA_CO",
	plot.types="studentGrowthPlot",
	sgPlot.years='2015',
	sgPlot.year.span=3,
	sgPlot.demo.report=TRUE,  # Use this argument to produce sample catalogue only
	parallel.config=list(BACKEND="PARALLEL", WORKERS=list(SG_PLOTS=12)))
	
```