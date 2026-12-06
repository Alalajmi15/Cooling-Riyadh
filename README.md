<p align="center">
  <img src="website/assets/images/cooling-riyadh-logo.png" alt="Cooling Riyadh Logo" width="520">
</p>

<h1 align="center">Cooling Riyadh</h1>

<p align="center">
  <strong>Mapping Urban Heat and Greening Priorities in Riyadh</strong><br>
  A Geospatial Data Science Approach
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-Geospatial%20Data%20Science-174D38">
  <img src="https://img.shields.io/badge/Machine%20Learning-K--Means-C5A45A">
  <img src="https://img.shields.io/badge/Spatial%20Statistics-PySAL-174D38">
  <img src="https://img.shields.io/badge/University%20of%20Pennsylvania-MUSA-C5A45A">
</p>

<p align="center">
  <a href="https://alalajmi15.github.io/Cooling-Riyadh/">
    <strong>Explore the Project Website</strong>
  </a>
  |
  <a href="https://alalajmi15.github.io/Cooling-Riyadh/index-ar.html">
    <strong>الموقع باللغة العربية</strong>
  </a>
</p>

---

## Project Overview

**Cooling Riyadh** examines how urban heat, vegetation, population, and the built environment vary across Riyadh, Saudi Arabia.

The project combines satellite imagery, population estimates, building footprints, geospatial analysis, machine learning, spatial statistics, and interactive mapping.

The main objective is to identify parts of Riyadh where high surface temperatures, limited vegetation, population exposure, and urban development overlap.

The project also examines spatial dependence, statistical relationships between urban indicators, and the sensitivity of greening priority results to changes in analytical weights and spatial resolution.

> **Research Question:**  
> Where are the hottest and least vegetated populated areas in Riyadh, and which areas could be prioritized for further evaluation of urban greening interventions?

### Research Objectives

- Map the spatial distribution of urban heat and vegetation.
- Characterize population exposure and building coverage.
- Identify recurring urban profiles using unsupervised machine learning.
- Develop a relative greening priority index.
- Examine statistical relationships and spatial dependence.
- Evaluate the robustness of greening priority results.

---

## Key Project Metrics

| Metric | Value |
|---|---:|
| Core Data Sources | 4 |
| Final Analysis Cells | 4,700 |
| Spatial Analysis Grid | 500 m × 500 m |
| Coordinate Reference System | EPSG:32638 |
| Urban Cluster Profiles | 5 |
| Mean LST | 51.1 °C |
| Observed LST Range | 40.7–57.7 °C |
| Estimated Population Represented | 6.28 million |
| High and Very High Priority Cells | 1,880 |
| Additional Statistical Analyses | 9 |
| Weight Sensitivity Scenarios | 5 |
| Stable High-Priority Cells Across Scenarios | 1,196 |
| Spatial Resolutions Evaluated | 500 m, 1,000 m, 2,000 m |

---

## Study Area

The study focuses on the urban area of **Riyadh, Saudi Arabia**.

The study boundary was derived from the **Copernicus Global Human Settlement Urban Centre Database (GHS-UCDB R2024A)** and was used to clip and organize the spatial datasets throughout the project.

All spatial datasets were prepared using **UTM Zone 38N (EPSG:32638)**.

The nominal spatial analysis resolution is 500 m × 500 m. Cells along the study boundary may have smaller actual areas due to clipping.

---

## Data Sources

| Dataset | Purpose | Source |
|---|---|---|
| Landsat Collection 2 Level-2 | Land Surface Temperature and NDVI | U.S. Geological Survey |
| WorldPop 2026 | Estimated population distribution | WorldPop |
| Microsoft Building Footprints | Building count, footprint area, and coverage | Microsoft |
| GHS-UCDB R2024A | Riyadh study boundary | Copernicus / European Commission |

Two Landsat scenes acquired on **August 25 and 26, 2026** were used to calculate surface temperature and vegetation conditions.

The datasets were processed and integrated using a common **500 m × 500 m analysis grid** so that variables from different sources could be compared at the same spatial scale.

### Primary Urban Indicators

| Indicator | Description |
|---|---|
| Land Surface Temperature | Mean surface temperature within each grid cell |
| NDVI | Mean vegetation index within each grid cell |
| Population | Estimated population count within each grid cell |
| Building Coverage | Percentage of grid cell area covered by mapped building footprints |

---

## Overall Research Workflow

The project uses two separate analytical methods:

- K-Means clustering to identify similar urban profiles.
- Weighted scoring to identify relative greening priority levels.

Both methods use the same four input indicators.

```mermaid
flowchart TD
    A["Data Acquisition"] --> B["Geospatial Data Preparation"]
    B --> C["500 m Spatial Grid"]
    C --> D["4,700 Valid Analysis Cells"]
    D --> E["LST · NDVI · Population · Building Coverage"]

    E --> F["StandardScaler"]
    E --> G["MinMaxScaler"]

    F --> H["K-Means Clustering"]
    G --> I["Weighted Priority Score"]

    H --> J["Five Urban Profiles"]
    I --> K["Five Relative Priority Classes"]

    J --> L["Cluster and Priority Comparison"]
    K --> L

    E --> M["Statistical and Spatial Analysis"]
    J --> M
    K --> M

    M --> N["Exploratory Analysis"]
    M --> O["Statistical Modeling"]
    M --> P["Robustness Assessment"]

    L --> Q["Integrated Research Interpretation"]
    N --> Q
    O --> Q
    P --> Q

    Q --> R["Urban Planning Decision Support"]

    classDef green fill:#174D38,color:#FFFFFF,stroke:#C5A45A
    classDef gold fill:#C5A45A,color:#103A2B,stroke:#174D38
    classDef ivory fill:#FAF7F0,color:#174D38,stroke:#C5A45A

    class A,B,C,D,E,F,H,J,L,M,Q,R green
    class G,I,K gold
    class N,O,P ivory
```

---

## Analysis Workflow

### 1. Data Preparation

Spatial datasets were cleaned, checked, reprojected where necessary, and clipped to the Riyadh study boundary.

### 2. Satellite Processing

Landsat Collection 2 Level-2 imagery was used to calculate:

- **Land Surface Temperature (LST)**
- **Normalized Difference Vegetation Index (NDVI)**

The QA_PIXEL band was used to exclude clouds, cloud shadows, and invalid observations.

The two Landsat scenes were combined into a 30 m mosaic. Mean LST and NDVI were then calculated within each analysis grid cell using zonal statistics.

### 3. Built Environment Analysis

Microsoft Building Footprints were clipped to Riyadh and summarized within the 500 m analysis grid.

For each grid cell, the following variables were calculated:

- Building count
- Total building footprint area
- Building coverage percentage

Building coverage was calculated by dividing the building footprint area within each cell by its actual grid cell area.

### 4. Population Exposure

WorldPop population estimates were summarized within the same 500 m grid.

This makes it possible to compare population with heat, vegetation, and building conditions using one consistent spatial unit.

The population indicator represents estimated population count rather than population density or directly measured human heat exposure.

### 5. Final Spatial Dataset

After integrating the different datasets, the final analysis contained:

**4,700 valid 500 m analysis cells**

Each valid cell includes information on:

- Surface temperature
- Vegetation
- Population
- Building intensity

---

## Machine Learning

### K-Means Urban Clustering

K-Means clustering was used to explore whether grid cells with similar environmental and urban characteristics could be grouped together.

Four standardized variables were included:

1. Mean Land Surface Temperature
2. Mean NDVI
3. Population
4. Building Coverage Percentage

StandardScaler was used to make the variables comparable before clustering.

### Model Configuration

| Parameter | Value |
|---|---|
| Algorithm | K-Means |
| Feature Scaling | StandardScaler |
| Cluster Counts Tested | 2–8 |
| Selected Cluster Count | 5 |
| Random State | 42 |
| Number of Initializations | 20 |

### Cluster Evaluation

Both the Elbow Method and Silhouette Score were considered to evaluate alternative clustering solutions.

<p align="center">
  <img src="website/assets/statistical/02_cluster_evaluation.png" alt="K-Means Cluster Evaluation" width="850">
</p>

| Number of Clusters | Silhouette Score |
|---:|---:|
| 2 | 0.3494 |
| 3 | 0.3446 |
| 4 | 0.3665 |
| 5 | 0.3642 |
| 6 | 0.2957 |
| 7 | 0.2979 |
| 8 | 0.2705 |

Although four clusters achieved the highest silhouette score, the five-cluster solution achieved a very similar result.

The difference was only 0.0023. Five clusters were retained to preserve additional urban profile detail and interpretability.

This represents a practical analytical choice rather than evidence of a uniquely optimal cluster count.

### Urban Profiles

| Urban Profile | Number of Cells |
|---|---:|
| Hot Dense Built-Up | 449 |
| Dense Populated Urban | 2,163 |
| Hot Low-Density Peripheral | 1,085 |
| Greener Cooler Areas | 207 |
| Cooler Lower-Density | 796 |
| **Total** | **4,700** |

These names were assigned after reviewing the characteristics of each cluster.

They are descriptive labels rather than official land-use classifications.

---

## Greening Priority Screening

A separate priority score was calculated to identify grid cells where several conditions occur together:

- Higher surface temperature
- Lower vegetation
- Higher population
- Greater building coverage

### Indicator Normalization

MinMaxScaler was used to normalize the four indicators to a range between zero and one.

The normalized NDVI values were reversed so that lower vegetation received higher priority scores.

### Priority Weights

| Indicator | Weight |
|---|---:|
| High Land Surface Temperature | 35% |
| Low Vegetation | 30% |
| Population Exposure | 25% |
| Building Coverage | 10% |

<p align="center">
  <img src="website/assets/images/maps/Riyadh_Priority_Weights_Chart.png" alt="Greening Priority Weights" width="650">
</p>

### Priority Equation

```math
P_i=0.35L_i+0.30V_i+0.25N_i+0.10B_i
```

Where:

- L represents normalized land surface temperature.
- V represents reversed normalized NDVI.
- N represents normalized population count.
- B represents normalized building coverage.

### Priority Classification

The final score was divided into five relative priority classes using quantile classification:

- Very Low
- Low
- Moderate
- High
- Very High

A total of **1,880 cells** were classified as High or Very High priority.

These represent 40% of the original analysis cells by design.

### Interpretation

The priority score is intended as a **spatial screening tool**.

It does not mean that every high-priority grid cell should automatically receive new trees or other greening interventions.

The weights were selected by the researcher and were not statistically estimated or learned by a machine learning model.

---

## AI-Assisted Priority Interpretation

The K-Means clusters were compared with the separately calculated priority classes to examine whether particular urban profiles were more frequently associated with high-priority areas.

| Urban Profile | High or Very High Priority Share |
|---|---:|
| Hot Dense Built-Up | 72.6% |
| Dense Populated Urban | 69.9% |

K-Means was used only to identify recurring urban profiles.

The priority score was calculated separately using the weighted indicators described above.

The clustering helps interpret the priority results, but it does not generate or predict the priority score.

Because both methods use the same input indicators, agreement between their results should not be interpreted as independent validation.

---

## Statistical and Spatial Analysis

An additional analytical workflow was developed to strengthen the statistical interpretation of the original project.

The original dataset, K-Means clusters, priority scores, and classifications were preserved.

The statistical extension consists of nine analytical components.

```mermaid
flowchart TD
    A["Original 500 m Spatial Dataset"] --> B["Exploratory Analysis"]
    A --> C["Statistical Modeling"]
    A --> D["Robustness Assessment"]

    B --> B1["01 - Correlation Analysis"]
    B --> B2["02 - Cluster Evaluation"]
    B --> B3["03 - Global Moran's I"]
    B --> B4["04 - LISA"]

    C --> C1["05 - OLS Regression"]
    C --> C2["06 - Spatial Regression"]
    C --> C3["07 - GWR"]

    D --> D1["08 - Weight Sensitivity"]
    D --> D2["09 - MAUP"]

    B1 --> E["Integrated Statistical Interpretation"]
    B2 --> E
    B3 --> E
    B4 --> E
    C1 --> E
    C2 --> E
    C3 --> E
    D1 --> E
    D2 --> E

    classDef green fill:#174D38,color:#FFFFFF,stroke:#C5A45A
    classDef ivory fill:#FAF7F0,color:#174D38,stroke:#C5A45A
    classDef gold fill:#C5A45A,color:#103A2B,stroke:#174D38

    class A,E green
    class B,C,D gold
    class B1,B2,B3,B4,C1,C2,C3,D1,D2 ivory
```

### 01. Correlation Analysis

Pearson correlation was used to examine linear relationships between the four urban indicators.

<p align="center">
  <img src="website/assets/statistical/01_correlation_heatmap.png" alt="Pearson Correlation Matrix" width="700">
</p>

| Variable Pair | Pearson Correlation |
|---|---:|
| LST and NDVI | -0.380 |
| LST and Population | -0.229 |
| LST and Building Coverage | -0.096 |
| NDVI and Population | -0.099 |
| NDVI and Building Coverage | -0.340 |
| Population and Building Coverage | 0.693 |

NDVI showed the strongest linear association with LST among the three other indicators.

These results describe statistical associations rather than causal relationships.

### 02. Cluster Evaluation

Alternative K-Means solutions were evaluated using inertia and silhouette scores.

The additional evaluation supported retaining the original five-cluster solution as a practical choice for urban profile interpretation.

### 03. Global Spatial Autocorrelation

Global Moran's I was calculated using row-standardized Queen Contiguity spatial weights and 999 random permutations.

| Indicator | Moran's I | Pseudo p-value |
|---|---:|---:|
| Land Surface Temperature | 0.7951 | 0.001 |
| Population | 0.7337 | 0.001 |
| Building Coverage | 0.6146 | 0.001 |
| NDVI | 0.6071 | 0.001 |

<p align="center">
  <img src="website/assets/statistical/03_global_morans_i.png" alt="Global Moran's I Results" width="800">
</p>

All four indicators exhibited positive spatial autocorrelation.

Land Surface Temperature showed the strongest spatial clustering.

### 04. Local Spatial Autocorrelation (LISA)

Local Indicators of Spatial Association were used to identify spatial clusters and outliers.

<p align="center">
  <img src="website/assets/statistical/04_lisa_cluster_maps.png" alt="Local Spatial Autocorrelation Maps" width="850">
</p>

The analysis identified High-High, Low-Low, High-Low, and Low-High spatial patterns.

Local results were evaluated using an unadjusted significance threshold of 0.05.

Because multiple local tests were not adjusted, these results should be interpreted as exploratory spatial patterns.

### 05. Ordinary Least Squares Regression

OLS regression was used as a baseline model to examine relationships between surface temperature, vegetation, population, and building coverage.

| Model Metric | Result |
|---|---:|
| R-squared | 0.2212 |
| Adjusted R-squared | 0.2207 |
| RMSE | 1.6096 °C |
| MAE | 1.2162 °C |
| AIC | 17,820.22 |
| Residual Moran's I | 0.7664 |

The diagnostic results indicated heteroscedasticity and substantial spatial autocorrelation in the residuals.

These findings motivated the use of spatial regression models.

### 06. Spatial Regression

Spatial Lag and Spatial Error models were applied using the same explanatory variables.

| Model | AIC | Residual / Filtered Error Moran's I |
|---|---:|---:|
| OLS | 17,820.22 | 0.7664 |
| Spatial Lag | 11,635.47 | 0.0259 |
| Spatial Error | 11,261.96 | -0.0202 |

<p align="center">
  <img src="website/assets/statistical/06_spatial_regression_comparison.png" alt="Spatial Regression Model Comparison" width="850">
</p>

The Spatial Error model was provisionally preferred among the three models based on AIC and diagnostic results.

Both spatial models substantially reduced remaining spatial autocorrelation, although statistically significant spatial dependence remained.

### 07. Geographically Weighted Regression

Geographically Weighted Regression was used to examine spatial variation in the estimated relationships between surface temperature and urban characteristics.

The model used an adaptive bisquare kernel with a bandwidth of 49 neighboring observations selected using AICc.

| Metric | OLS | GWR |
|---|---:|---:|
| R-squared | 0.2212 | 0.8916 |
| Adjusted R-squared | 0.2207 | 0.8682 |
| AIC | 17,820.22 | 10,217.34 |
| RMSE | 1.6096 | 0.6005 |
| Residual Moran's I | 0.7664 | 0.0949 |

<p align="center">
  <img src="website/assets/statistical/07_gwr_local_maps.png" alt="Geographically Weighted Regression Maps" width="850">
</p>

GWR improved in-sample model fit by allowing estimated relationships to vary geographically.

The local coefficients remain exploratory. Spatial cross-validation and local multicollinearity assessment were not conducted.

The improved model fit should not be interpreted as independent predictive validation.

### 08. Weight Sensitivity Analysis

Five weighting scenarios were evaluated to examine the stability of the greening priority results.

| Scenario | LST | Low Vegetation | Population | Buildings |
|---|---:|---:|---:|---:|
| Original | 35% | 30% | 25% | 10% |
| Equal Weights | 25% | 25% | 25% | 25% |
| Heat-Focused | 50% | 25% | 15% | 10% |
| Vegetation-Focused | 25% | 50% | 15% | 10% |
| Population-Focused | 25% | 20% | 45% | 10% |

<p align="center">
  <img src="website/assets/statistical/08_sensitivity_comparison.png" alt="Priority Weight Sensitivity Comparison" width="850">
</p>

| Alternative Scenario | Spearman Rank Correlation | High-Priority Retention |
|---|---:|---:|
| Equal Weights | 0.9719 | 91.44% |
| Heat-Focused | 0.9119 | 83.88% |
| Vegetation-Focused | 0.9706 | 92.50% |
| Population-Focused | 0.9412 | 84.79% |

A total of **1,196 cells** remained High or Very High priority across all five tested scenarios.

These represent:

- 25.45% of all analysis cells.
- Approximately 63.6% of the original High and Very High priority cells.

<p align="center">
  <img src="website/assets/statistical/08_sensitivity_maps.png" alt="Spatial Priority Stability Across Weighting Scenarios" width="850">
</p>

These stable locations provide a useful starting point for further planning assessment.

The analysis evaluates robustness under the selected scenarios rather than proving that the original weights are optimal.

### 09. Modifiable Areal Unit Problem (MAUP)

The effects of spatial aggregation were assessed by comparing the original 500 m grid with aggregated spatial units at nominal resolutions of 1,000 m and 2,000 m.

| Metric | 500 m | 1,000 m | 2,000 m |
|---|---:|---:|---:|
| Spatial Units | 4,700 | 1,190 | 331 |
| LST Standard Deviation | 1.8242 | 1.6780 | 1.5917 |
| LST–NDVI Correlation | -0.3798 | -0.4120 | -0.4329 |
| High-Priority Retention | 100% | 82.71% | 78.19% |
| Priority Class Agreement | 100% | 56.11% | 44.70% |
| Spearman Rank Correlation | 1.0000 | 0.8755 | 0.7534 |

<p align="center">
  <img src="website/assets/statistical/09_maup_statistical_comparison.png" alt="Spatial Scale Statistical Comparison" width="850">
</p>

<p align="center">
  <img src="website/assets/statistical/09_maup_priority_maps.png" alt="Greening Priority Maps Across Spatial Resolutions" width="850">
</p>

Spatial aggregation reduced the observed variation in LST and changed some statistical relationships and priority classifications.

The original 500 m grid was retained as the primary analysis unit because it provides greater spatial detail.

The analysis examines scale effects using centroid-based aggregation. Alternative zoning configurations and grid origins were not evaluated.

---

## Original Analysis Consistency

The statistical extension was compared with the saved original analysis outputs to confirm that the original project results were preserved.

| Consistency Check | Result |
|---|---|
| Original Analysis Cells | 4,700 |
| Original Input Variables | Preserved |
| Original Five Urban Profiles | Preserved |
| Adjusted Rand Index | 1.000000 |
| Maximum Original Priority Score Difference | 0 |
| Original Priority Classification Agreement | 100% |
| Original High and Very High Priority Cells | 1,880 |

These checks establish consistency with the saved original analytical results.

They do not represent independent external validation.

---

## Interactive Web Visualization

A bilingual Quarto website was developed to present the main maps, results, methods, statistical analyses, and interpretations.

The website is available in both English and Arabic.

| Website Section | Description |
|---|---|
| [Home](https://alalajmi15.github.io/Cooling-Riyadh/) | Project overview and research objectives |
| [Urban Heat](https://alalajmi15.github.io/Cooling-Riyadh/urban-heat.html) | Spatial distribution of Land Surface Temperature |
| [Vegetation & Buildings](https://alalajmi15.github.io/Cooling-Riyadh/vegetation-buildings.html) | NDVI and building coverage |
| [Population Exposure](https://alalajmi15.github.io/Cooling-Riyadh/population.html) | Estimated population distribution |
| [AI & Priority Areas](https://alalajmi15.github.io/Cooling-Riyadh/priority.html) | Urban profiles and greening priorities |
| [Statistical Analysis](https://alalajmi15.github.io/Cooling-Riyadh/statistical-analysis.html) | Nine statistical and spatial analyses |
| [Methods & Data](https://alalajmi15.github.io/Cooling-Riyadh/methods.html) | Complete research methodology, workflows, equations, tools, and references |

**Live Website:** [Cooling Riyadh](https://alalajmi15.github.io/Cooling-Riyadh/)

**Arabic Website:** [تبريد الرياض](https://alalajmi15.github.io/Cooling-Riyadh/index-ar.html)

---

## Repository Structure

```text
Cooling-Riyadh/
│
├── Data/
│   ├── boundary/
│   ├── landsat/
│   ├── Population/
│   └── building_footprints/
│
├── notebooks/
│   ├── 01_data_setup_and_building_footprints.ipynb
│   ├── 02_ai_clustering_and_priority_analysis.ipynb
│   ├── 03_interactive_web_maps.ipynb
│   ├── 04_ai_assisted_priority_analysis.ipynb
│   └── 05_statistical_and_spatial_analysis.ipynb
│
├── outputs/
│   ├── rasters/
│   ├── statistical_analysis/
│   ├── Riyadh_500m_Final_Analysis_Grid.gpkg
│   ├── Riyadh_500m_Final_Analysis_Table.csv
│   ├── Riyadh_500m_Clustering_and_Greening_Priority.gpkg
│   └── Riyadh_500m_Clustering_and_Greening_Priority.csv
│
├── docs/
│
├── website/
│   ├── assets/
│   │   ├── images/
│   │   ├── interactive/
│   │   ├── maps/
│   │   └── statistical/
│   │
│   ├── index.qmd
│   ├── index-ar.qmd
│   ├── urban-heat.qmd
│   ├── urban-heat-ar.qmd
│   ├── vegetation-buildings.qmd
│   ├── vegetation-buildings-ar.qmd
│   ├── population.qmd
│   ├── population-ar.qmd
│   ├── priority.qmd
│   ├── priority-ar.qmd
│   ├── statistical-analysis.qmd
│   ├── statistical-analysis-ar.qmd
│   ├── methods.qmd
│   ├── methods-ar.qmd
│   ├── styles.css
│   └── _quarto.yml
│
├── presentation/
│   ├── Cooling_Riyadh_Final_Presentation.pptx
│   └── Cooling_Riyadh_Supplementary_Analysis P2.pptx
├── scripts/
├── .gitignore
└── README.md
```

The structure above summarizes the main analytical and website components. Some original source datasets may not be included in the public repository.

---

## Main Analytical Notebooks

### `01_data_setup_and_building_footprints.ipynb`

This notebook contains the main data preparation workflow:

- Riyadh boundary preparation
- Microsoft Building Footprint processing
- Population integration
- Landsat processing
- NDVI calculation
- Land Surface Temperature calculation
- 500 m grid construction
- Dataset integration
- Exploratory spatial analysis

### `02_ai_clustering_and_priority_analysis.ipynb`

This notebook contains:

- Variable preparation
- Standardization
- K-Means evaluation
- Final five-cluster model
- Cluster interpretation
- Weighted priority calculation
- Priority classification
- Static analytical maps

### `03_interactive_web_maps.ipynb`

This notebook creates interactive maps for:

- Land Surface Temperature
- Vegetation
- Building coverage
- Population
- K-Means clusters
- Greening priority

### `04_ai_assisted_priority_analysis.ipynb`

This notebook compares the K-Means urban profiles with the final priority classes and examines how strongly each profile is associated with High and Very High priority areas.

### `05_statistical_and_spatial_analysis.ipynb`

This notebook extends the original analytical workflow through:

- Pearson correlation analysis
- Elbow Method and Silhouette Score
- Global Moran's I
- Local Indicators of Spatial Association
- OLS regression and diagnostics
- Spatial Lag regression
- Spatial Error regression
- Geographically Weighted Regression
- Weight sensitivity assessment
- Spatial scale assessment (MAUP)
- Original analysis consistency checks

The statistical outputs are organized within:

```text
outputs/statistical_analysis/
```

The notebook preserves the original project results while providing additional statistical evidence and methodological interpretation.

---

## Technology Stack

### Geospatial Analysis

- **Python** — primary programming language for the geospatial data science workflow.
- **GeoPandas** — vector spatial data processing and spatial operations.
- **Rasterio** — reading and processing raster datasets.
- **Rasterstats** — grid-level zonal statistics.
- **QGIS** — spatial dataset inspection, coordinate-system checks, visualization, and quality control.

### Data Analysis and Machine Learning

- **Pandas** — tabular data preparation, integration, summary statistics, and CSV outputs.
- **NumPy** — numerical calculations and array operations.
- **Scikit-learn** — StandardScaler, MinMaxScaler, K-Means, and cluster evaluation.

### Statistical and Spatial Modeling

- **SciPy** — statistical analysis and correlation calculations.
- **Statsmodels** — OLS regression and diagnostic tests.
- **libpysal** — spatial weights and spatial relationships.
- **esda** — global and local spatial autocorrelation.
- **spreg** — spatial regression models.
- **mgwr** — geographically weighted regression.

### Visualization

- **Matplotlib** — static analytical figures and maps.
- **Folium** — interactive web maps.

### Development and Workflow

- **Jupyter Notebook** — analytical workflow organization and execution.
- **Quarto** — development and rendering of the bilingual website.
- **GitHub / GitHub Desktop** — version control, repository management, and deployment through GitHub Pages.

### Spatial Data and Output Formats

- GeoPackage
- GeoTIFF
- CSV
- PNG
- SVG
- HTML

---

## Reproducibility

The project uses a dedicated Conda environment:

```bash
conda activate cooling-riyadh
```

The notebooks are organized in the following order:

```text
01 → Data preparation and integration
02 → Machine learning and priority analysis
03 → Interactive maps
04 → Cluster-priority interpretation
05 → Statistical and spatial analysis
```

The fifth notebook uses the existing original analytical outputs.

The original datasets should be obtained from their respective providers where required.

### Website Rendering

From the `website` directory:

```bash
quarto render
```

For a local preview:

```bash
quarto preview
```

The website is rendered into the `docs/` directory for GitHub Pages deployment.

---

## Limitations

### Satellite Timing

The Land Surface Temperature results represent conditions observed during two selected Landsat dates rather than a continuous or long-term record of urban heat.

### Surface Temperature

LST measures surface temperature rather than direct air temperature or human thermal comfort.

### Vegetation

NDVI indicates vegetation presence but does not distinguish individual trees from grass, shrubs, or other vegetation types.

### Spatial Resolution

The 500 m grid provides a common spatial unit but generalizes smaller variations within individual cells.

### Population Estimates

WorldPop provides modeled population estimates rather than official neighborhood-level census counts.

### Building Footprints

Building coverage represents the horizontal area occupied by mapped buildings. It does not account for building height, occupancy, construction materials, land use, or energy consumption.

### Priority Weights

The priority weights were selected for this project and were not estimated from observed intervention outcomes.

### Statistical Inference

Correlation and regression results describe statistical associations and do not establish causal relationships.

The OLS model exhibited heteroscedasticity and spatial autocorrelation.

### Local Spatial Statistics

LISA results were evaluated without multiple-testing correction and should be treated as exploratory.

### Model Validation

Regression performance was evaluated within the available analysis sample.

Independent spatial cross-validation was not conducted.

GWR coefficients may be sensitive to the selected bandwidth and local multicollinearity.

### Weight Sensitivity

The sensitivity assessment evaluates selected weighting scenarios rather than all possible weight combinations.

### Modifiable Areal Unit Problem

The MAUP analysis evaluates selected spatial aggregation scales.

Alternative grid origins and zoning configurations were not evaluated.

### Intervention Suitability

A High or Very High priority score does not automatically mean that a location is suitable for tree planting.

Additional information is required before implementing interventions, including:

- Land ownership
- Utilities
- Water and irrigation availability
- Street design
- Infrastructure constraints
- Existing green infrastructure
- Implementation feasibility

---

## Planning Implications

The project provides a spatial screening framework for urban cooling and greening assessment.

The results can support:

- Identification of areas requiring further evaluation.
- Comparison of recurring urban environmental conditions.
- Exploration of population exposure to high surface temperatures.
- Prioritization of more detailed planning studies.
- Assessment of the stability of spatial priority results.

The 1,196 cells that remained High or Very High priority across all tested weighting scenarios may provide a useful starting point for further investigation.

The project is not a final intervention plan, and the results should be combined with additional planning, engineering, environmental, and implementation data.

---

## References and Data Sources

### Primary Data

- [USGS — Landsat Collection 2 Level-2 Science Products](https://www.usgs.gov/landsat-missions/landsat-collection-2-level-2-science-products)
- [WorldPop](https://hub.worldpop.org/)
- [Microsoft Global ML Building Footprints](https://github.com/microsoft/GlobalMLBuildingFootprints)
- [European Commission JRC — GHS Urban Centre Database R2024A](https://human-settlement.emergency.copernicus.eu/ghs_ucdb_2024.php)

### Software and Technical Documentation

- [GeoPandas](https://geopandas.org/)
- [Rasterio](https://rasterio.readthedocs.io/)
- [Scikit-learn](https://scikit-learn.org/)
- [SciPy](https://scipy.org/)
- [Statsmodels](https://www.statsmodels.org/)
- [PySAL](https://pysal.org/)
- [Folium](https://python-visualization.github.io/folium/)
- [Quarto](https://quarto.org/)

---

## Academic Context

This project was developed for:

**MUSA 5500 — Geospatial Data Science in Python**  
Master of Urban Spatial Analytics  
Weitzman School of Design  
University of Pennsylvania

**Instructor:** Dr. Xiaojiang Li  
**Semester:** Fall 2026

The project applies methods from geospatial data science, including:

- Raster processing
- Vector analysis
- Integration of multiple spatial datasets
- Machine learning
- Spatial prioritization
- Statistical analysis
- Spatial autocorrelation
- Spatial regression
- Sensitivity assessment
- Interactive web mapping
- Reproducible notebook workflows

---

## Author

### Alhaylam Fahad Alajmi

**Civil Engineer · Urban Spatial Analytics Graduate Student**

Master of Urban Spatial Analytics  
University of Pennsylvania

B.S. Civil Engineering  
Texas A&M University

Professional background:

- WSP — Green Riyadh
- Bechtel — NEOM

Professional certifications:

- PMP
- PMI-RMP
- P3O Foundation

Areas of interest:

**Smart Cities · GIS · Urban Analytics · Geospatial Data Science · AI-Enabled Urban Decision-Making**

---

## Project Status

| Component | Status |
|---|---|
| Data Preparation and Integration | Complete |
| Machine Learning Analysis | Complete |
| Greening Priority Analysis | Complete |
| Interactive Maps | Complete |
| Statistical and Spatial Analysis | Complete |
| Weight Sensitivity Assessment | Complete |
| MAUP Assessment | Complete |
| English Website | Complete |
| Arabic Website | Complete |
| Academic Presentation and Report | Complete |

---

## Data Attribution

This repository contains code and derived project outputs developed for academic purposes.

The original datasets remain subject to the terms and licensing conditions of their respective providers:

- U.S. Geological Survey
- WorldPop
- Microsoft
- Copernicus / European Commission

Source datasets should be obtained from the original providers where required.

---

<p align="center">
  <img src="website/assets/images/cooling-riyadh-logo.png" alt="Cooling Riyadh" width="180">
</p>

<h3 align="center">Cooling Riyadh</h3>

<p align="center">
  From Spatial Data to Informed Urban Planning
</p>

<p align="center">
  University of Pennsylvania | MUSA | 2026
</p>
