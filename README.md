# Exploring the relationship between income deprivation and health deprivation/disability in Leeds

## Project background

This project investigates the relationship between income deprivation and health deprivation/disability across Lower Layer Super Output Areas (LSOAs) in Leeds. It uses open official deprivation and geography data to examine whether neighbourhoods with higher income deprivation also tend to experience higher health-related deprivation.

The project has public good relevance because it can help identify neighbourhoods where social and health disadvantage overlap. These areas may require more targeted public health intervention, welfare support, preventative care and community investment.

## Research question

To what extent is income deprivation associated with health deprivation and disability across LSOAs in Leeds?

## Data sources

This project uses two open official data sources:

1. Ministry of Housing, Communities and Local Government, English Indices of Deprivation 2019  
   URL: https://www.gov.uk/government/statistics/english-indices-of-deprivation-2019

2. Office for National Statistics, LSOA geography data  
   URL: https://geoportal.statistics.gov.uk/

The processed dataset used for analysis is:

`data/processed/leeds_income_deprivation_health_deprivation_2019.csv`

## Folder structure

```text
GEOG5990M_leeds_deprivation_health/
├── data/
│   ├── raw/
│   └── processed/
│       └── leeds_income_deprivation_health_deprivation_2019.csv
├── metadata/
├── notebook/
│   └── GEOG5990M_report.ipynb
├── outputs/
│   ├── eda_income_score_distribution.png
│   ├── eda_health_score_distribution.png
│   ├── eda_income_health_scatter.png
│   ├── final_non_spatial_visualisation.png
│   └── final_spatial_visualisation.png
├── scripts/
├── README.md
└── github_link.txt
