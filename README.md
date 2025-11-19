Group: Nabhan Arif, Anupam Pradeep, Justin Maroldi, Calvin Peloso
Datasets used: Unemployment Rate in California provided by FRED and California Violent Crime Rate provided by data.gov.
Cleaning the Violent Crime Dataset
Ostensibly, the violent crime dataset contains 70 observations for each geographical area- one for each of the 5 strata (aggravated assault, forcible rape, murder and non-negligent manslaughter, robbery, and total violent crime) for each of the 14 years (2000-2013). Each geographical area should be uniquely identified by a geotype value- a FIPS state code, a region ID, a FIPS county code, or a FIPS place code. However, if we check how many observations there actually are for each geotype value, we get

## # A tibble: 9 × 2
##    nobs geotypes
##   <int>    <int>
## 1     2       12
## 2     4      471
## 3    10       34
## 4    12       10
## 5    14      557
## 6    20        2
## 7    50        2
## 8    70      546
## 9   140        5
That’s a lot of non-70’s, but we can simplify things by noticing that the actual unique values for strata level name are

## [1] "Aggravated assault"                   
## [2] "Forcible rape"                        
## [3] "Murder and non-negligent manslaughter"
## [4] "Robbery"                              
## [5] "Violent crime total"                  
## [6] "Jurisdiction does not report"
and that predictably, none of the “Jurisdiction does not report” observations have a “numerator” or “rate” listed, so they aren’t really of use to us.

## # A tibble: 1 × 2
##   numerator  rate
##       <dbl> <dbl>
## 1        NA    NA
So we can filter out those observations, and when we do, the table reduces to

## # A tibble: 4 × 2
##    nobs geotypes
##   <int>    <int>
## 1    20        2
## 2    50        2
## 3    70      546
## 4   140        5
Looking specifically at which geotye values don’t have 70 observations:

## # A tibble: 9 × 4
##   geotypevalue  nobs `Name(s)`                    year_range
##   <chr>        <int> <chr>                        <chr>     
## 1 02112           20 Angels city                  2010-2013 
## 2 02132           50 Angels City city             2000-2009 
## 3 06             140 California, Northeast Sierra 2000-2013 
## 4 39486          140 Lake Elsinore city           2000-2013 
## 5 49187           20 Moraga town                  2010-2013 
## 6 49194           50 Moraga town                  2000-2009 
## 7 53980          140 Orange city                  2000-2013 
## 8 58240          140 Porterville city             2000-2013 
## 9 83850          140 Weed city                    2000-2013
We can immediately see that Angels city and Moraga town have been split between two values for different years, and that for 200-2009 Angelc City is misnamed as “Angels City city.” Looking up a list of FIPS codes (geotype values are state FIPS codes for states region IDs for regions, county FIPS codes for counties, and place FIPS codes for places), we found that the actual codes (at least in the 2020 census) for the towns were 02122 and 49187, so that’s what we will use for them in our clean data. We can also see that value (region ID) for the Notheast Sierra region has the same as the value (FIPS code) for the state of California. For simplicity, we will replace California’s “06” with just a “6” in our clean data.

As for Lake Elsinore, Orange, Porterville, and Weed cities, upon inspection we found that each had two observations per strata per year- and for each pair was equal except for the denominator (population) and (when existent) the statistics calculated using the numerator and denominator columns. For three of the cities, it was easy to see which data to use and which to discard. For both Lake Elsinore and Porterville, only one of each pair had a denominator listed, while the other had NA in the denominator column, so we could just use the former. For Orange City, each pair had one observation with the denominator in the hundrends of thousands and the other in the low tens of thousands, and the dof_population column (which contains second records of populations from a different source than the denominator column) as well as a quick search online showed that Orange City’s actual population was in the hundreds of thousands. Weed City was a bit tricker, as the paired denominators were closer together, but in every pair one was greater than 2900 and the other was either less than 2900 or NA, and the dof_column shows Weed City’s population always being more than 2900, so we used the observations that were more consistent with the dof_population column.

In addition to these fixes, we excluded areas for which all observations had NA listed as the numerator (number of crimes), since there was no data we were interested in for those areas. After making these changes, we were able to use pivot_wider to make to transform our dataset into one with one observation per year, per geographic area.
