# Capstone Analysis - Tanner West
## Proposal Overview
### Organizational Need
  A university career services office wants to advise graduating data science students on where their starting salaries will stretch furthest. The office needs to know whether data scientist wages rise in proportion to local rents or whether high-cost metros systematically leave graduates with a heavier rent burden. A regression of wages on rents across U.S. metros would test this and identify metros where pay exceeds what local rent levels predict.
## Design of Data Analytics Solution
### Hypothesis
  I predict that smaller metros with less desirable environmental aspects will have a systematically smaller rent burden than large metros, or metros located near environmental features that greatly improve quality of life, such as the coast, a lake, or a mountain range.
### Analytical Method
  A Log-Log Ordinary Least Squares Regression across metros will be used to test how housing burden changes across U.S. metros as wages increase.
## Description of Dataset
### Source of Data
  Data Source 1: Occupational Employment and Wage Statistics (OES), May 2025 - Metropolitan and nonmetropolitan areas  
  Data Source 2: Department of Housing and Urban Development (HUD), September 2025 - Fair Market Rents
### Appropriateness of Dataset
  Data Source 1, OES Metros, is appropriate for supporting the organizational need because it contains wage estimates based on survey data for specific occupations across US metropolitan areas. These wage estimates allow for occupation-specific analyses and provide convenient area divisions for comparison.

  Data Source 2, HUD Fair Market Rents, is appropriate for supporting the organizational need because it contains estimates for rent + utilities for different size properties across US areas. Renting is the primary type of housing for new graduates, and it is likely to be the largest portion of one’s expenses. This makes it a good metric to look at when deciding where to move after graduation. 
### Data Collection Methods
  Both data sources are downloaded programmatically using a Python script that points to the download URL. The URLs in the script are provided below.  
OESM (.zip folder)  
  https://www.bls.gov/oes/special-requests/oesm25ma.zip  
FMR (.csv)  
  https://hudgis-hud.opendata.arcgis.com/api/download/v1/items/12d2516901f947b5bb4da4e780e35f07/csv?layers=0
### Completeness of Data
  The data sources I intend to use have few missing values; all are marked with a ‘*’ or ‘**’ depending on the value that is missing. Removing these rows will have little impact on the analysis. Data quality is high, with correct data types that are easy to work with and no outstanding value mistakes.
