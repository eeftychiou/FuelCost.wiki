Welcome to the Fuel Cost wiki! Here you will find information on how to use the tool and details on the calculations.

### Latest Changes
Revised GDP Calculation method to
* Estimate future GDP based on the inserted growth rate. Baseline GDP is 2020 for all Countries extrapolated thereafter.
Added grouping options to analyze effect on airports and air operators
* Return leg can now be excluded from the GDP calculations
* Display heatmap of connections between airports and country pairs depending on grouping option
* Added Flight growth option, which applies the specified growth rate for every year after 2024.


### Burden on GDP
1. Fist calculate all costs(ETD, SAF, ETS) for each flight departing the MS concerned and sum it up.
2. Double the cost in order to take into account both legs of the journey --> Sum(all costs). Extrapolation of return leg can now be turned off. 
3. Extrapolate the 2020 GDP as taken from [World Bank](https://data.worldbank.org/indicator/NY.GDP.MKTP.CN) using compound growth formula and inputs the Projection Year and GDP Growth --> Projected GDP in  year XXXX
4. Determine burden as a percentage = Sum(all costs)/Projected GDP in  year XXXX  per Country




