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
```

## Python packages

The notebook uses the following Python packages:

```text
pandas
matplotlib
statsmodels
zipfile
glob
os
```

## How to run the notebook

1. Open `notebook/GEOG5990M_report.ipynb` in Google Colab or Jupyter Notebook.
2. Make sure the data files are available in the project folder.
3. If running in Google Colab, upload the project data package when prompted.
4. Run all cells from top to bottom.
5. The output figures will be saved in the `outputs/` folder.

## Analysis workflow

The notebook performs the following steps:

1. Loads and inspects the processed Leeds LSOA dataset.
2. Checks key variables, missing values and duplicate LSOA identifiers.
3. Produces exploratory data visualisations.
4. Fits an ordinary least squares regression model.
5. Creates a final non-spatial scatter plot with a regression line.
6. Creates a final spatial visualisation using LSOA centroids.
7. Interprets the findings in relation to public good and local health planning.

## Key variables

The main variables used in the analysis are:

- `income_score_rate`: income deprivation score for each LSOA.
- `health_deprivation_score`: health deprivation and disability score for each LSOA.
- `income_health_priority_index`: combined standardised income-health priority index.
- `longitude` and `latitude`: LSOA centroid coordinates used for spatial visualisation.

## Outputs

The project produces:

1. An exploratory histogram of income deprivation scores.
2. An exploratory histogram of health deprivation and disability scores.
3. An exploratory scatter plot of income deprivation and health deprivation/disability.
4. An OLS regression model estimating the association between income deprivation and health deprivation/disability.
5. A final non-spatial scatter plot with regression line.
6. A final spatial centroid map showing income-health priority areas across Leeds LSOAs.

## Reproducibility notes

All analysis steps are documented in the Jupyter Notebook. The required data files are included in the project folder. The analysis uses open official data and relative file paths where possible. If running the notebook in Google Colab, the data package may need to be uploaded before running the notebook.

The spatial visualisation uses LSOA centroid coordinates rather than full LSOA polygon boundaries. Therefore, the final spatial figure should be interpreted as a neighbourhood location map rather than a precise polygon choropleth.

## Limitations

The analysis is based on area-level LSOA data, so it cannot be used to make claims about individual residents. The OLS model identifies association rather than causation. The deprivation indicators are from 2019, so they may not fully represent current local conditions.

## GenAI acknowledgement

I acknowledge the use of ChatGPT-5.5 Thinking (OpenAI, https://chat.openai.com/) as a support tutor to help structure the project workflow, explain Python code, support debugging, and improve the clarity of written interpretation. All code and written explanations were reviewed and adapted by the author.
