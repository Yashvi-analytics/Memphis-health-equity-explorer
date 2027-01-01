# Memphis Health Equity Explorer

An interactive dashboard looking at how chronic disease varies across Shelby County, Tennessee, and how it lines up with social vulnerability, down to the census-tract level.

Live dashboard:
https://public.tableau.com/views/MemphisHealthEquityExplorer/ExecutiveOverview

# Research question
How does chronic disease burden vary across communities in Shelby County, TN, and how it is associated with social vulnerability?

# Data sources 
| Dataset | Year | Geography | Use |

|CDC PLACES (GIS-friendly) | 2025 release (2023 BRFSS) | Census tract | Modeled prevalence for diabetes, obesity, hypertension, smoking | 
|CDC/ATSDR Social Vulnerability Index | 2022 (2018-2022 ACS) | Census tract | Social vulnerability ranking (overall and 4 themes) |
|US Census TIGER / cartographic boundaries | 2023 | Census tract | Tract map geometry |

All estimates are model-based, not direct counts.

## Method 
- Built in Tableau Public.
- Filtered CDC data to Shelby County (245 tracts) and trimmed statewide SVI to Shelby.
- Joined all three sources on the 11-digit census-tract code (GEOID, TRACTFIPS,  FIPS), casting the codes to text so they would match.
- Cleaned missing data: dropped unpopulated special-use tracts with no estimates, and handled SVI's -999 missing-value code.
- Added a calculated field flagging "double-burden" tracts: those in the top quartile of vulnerability and above the county average for diabetes.

# Key findings
- County-wide modeled estimates: obesity 41.1%, hypertension 44.0%, smoking 19.4%, diabetes 17.3%
- Estimated diabetes ranges from about 7% to 34% across tracts, a roughly fivefold gap.
- Social vulnerability and diabetes are strongly associated (R-squared = 0.59, p < 0.0001).
- 98 of 245 tracts ( about 40%) carry a double burden of high vulnerability and above-average diabetes.

# Limitations
- Estimates are modeled small-area estimates, not observed counts.
- The analysis is ecological (tract-level), so associations describe places, not individuals, and do not imply causation.
- County KPIs are plain averages of tract estimates, not population-weighted.
- Health and vulnerability data come from slightly different years.

# Author
Yashvi Patel, MPH (Epidemiology and Biostatistics), University of Memphis
