### 2014 SGP Analyses

For the 2014 WIDA/ACCESS analyses, we are analyzing data for the first time and use the [```analyzeSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/analyzeSGP.R) function.  The source code can be copied and pasted into R or executed using the R `source` command. Note that the paths associated with the data being loaded might have to be adjusted based upon how your folders are set up. 

In this analysis, [`analyzeSGP`](https://github.com/CenterForAssessment/SGP/blob/master/R/analyzeSGP.R) takes the WIDA_CO_Data_LONG object containing the 2011-2014 data runs all the 2014 analyses.


```R
############################################################################################
###
### Script for formatting ACCESS (Colorado WIDA) Data and Running SGP calculations
###
############################################################################################

### Load SGP Package

require(SGP)


### Load 2011-14 data

load("Data/WIDA_CO_Data_LONG.Rdata")


### abcSGP  -  Prepare, Analyze, Combine, Summarize and Output SGPs

WIDA_CO_SGP <- abcSGP(
	sgp_object = WIDA_CO_Data_LONG, state="WIDA_CO",
	steps=c("prepareSGP", "analyzeSGP", "combineSGP", "summarizeSGP", "outputSGP"),
	years="2014",
	sgp.percentiles.baseline = FALSE,
	sgp.projections.baseline = FALSE,
	sgp.projections.lagged.baseline = FALSE,
	sgp.target.scale.scores=TRUE,
	simulate.sgps=FALSE,
	outputSGP.output.type=c("LONG_Data", "LONG_FINAL_YEAR_Data"),
	parallel.config=list(BACKEND="PARALLEL", 
		WORKERS=list(
			PERCENTILES=12, PROJECTIONS=12, LAGGED_PROJECTIONS=12, 
			SGP_SCALE_SCORE_TARGETS=12, 
			SUMMARY=12)))


### Save results

save(WIDA_CO_SGP, file="Data/WIDA_CO_SGP.Rdata")
```

Running this analysis will internally run the five steps mentioned earlier by performing the following:

1. [```prepareSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/prepareSGP.R) Combines the 2014 LONG data file with the existing longitudinal LONG file in *WIDA_CO_SGP@Data* and run checks associated with `prepareSGP` on merge result.
2. [```analyzeSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/analyzeSGP.R) Performs 2014 SGP analyses including student growth percentiles, baseline student growth percentiles, student growth projections, baseline student growth projections, lagged 
student growth projections, lagged baseline student growth projections. 
3. [```combineSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/combineSGP.R) Merges results from 2014 analyses back into the master longitudinal record, *WIDA_CO_SGP@Data*, and calculates/creates scale scores associated with SGP targets.
4. [```summarizeSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/summarizeSGP.R) Saves previous summaries to hard disk, *WIDA_CO_SGP@Summary*, as *WIDA_CO_SGP_Summary_2012.Rdata* and calculates new summaries for the current year.
5. [```outputSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/outputSGP.R) Exports data in multiple formats: 
  * *WIDA_CO_SGP_Data_LONG.txt.zip* a pipe delimited copy of *WIDA_CO_SGP@Data*, the complete master longitudinal record.
  * *WIDA_CO_SGP_Data_LONG_2014.txt.zip* a pipe delimited copy of the 2014 longitudinal record subsetted from *WIDA_CO_SGP@Data*.
  * *WIDA_CO_SGPData_WIDE.txt.zip* a pipe delimited WIDE version of the master longitudinal record, *WIDA_CO_SGP@Data*.


### Produce the Individual Student Reports (ISRs)

The sixth step of SGP analyses is the "visualization" step.  This step is run externally from the `abcSGP` function because the Individual Student Reports (ISRs) are the only visualizations needed for the WIDA/ACCESS analyses. The following code produces the 2014 ISRs.  These reports are limited to show only the past two years of test scores, which therefore also limits the growth displayed to a single year.

``` R

visualizeSGP(
	WIDA_CO_SGP,# state="WIDA_CO",
	plot.types="studentGrowthPlot",
	sgPlot.years='2014',
	sgPlot.year.span=2,
	sgPlot.demo.report=TRUE # Use this argument to produce sample catalogue only
	parallel.config=list(BACKEND="PARALLEL", WORKERS=list(SG_PLOTS=12)))
	
```
