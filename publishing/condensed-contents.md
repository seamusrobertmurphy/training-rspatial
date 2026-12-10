# Condensed contents

Built on 9 December 2026 and updated on 10 December 2026 from the section headings of the chapter files as they stand, with the parts still to write listed under each subject. The outline it follows is `condensed-outline.md`. Word counts include code.

The book is narrated by an auditor. Uncertainty is the guiding measure in every subject. Every worked example is given in R and Python, with a toggle between the two in the web edition.

The worked examples use three public sites. The ForestGEO plot in Virginia has every stem mapped under lidar. Rondonia, Brazil, from the `sitsdata` package, carries classification and the time series. NEON's Soaproot Saddle site in California's Sierra Nevada, under review, has 37 permanent plots and 3,953 tagged plants in 35 species, inside lidar flown in 2019, 2021 and 2023, around the Creek Fire of September 2020.

## 1. Area

Where is the project, and how far off can a coordinate be?

### Identification and correction of positional error in forest carbon project boundaries and points

`01-positional-accuracy.qmd`, 4,653 words.

1. Scope
2. Study Data
3. Positional Provenance
4. Geometry Types
5. Area Measurement
6. Coordinate Reference Systems
7. Transformation Provenance
8. Projection Distortion
9. Zone Boundaries
10. GNSS Accuracy Assessment
11. Documentation Requirements
12. Geometry Engines
13. Submission Requirements
14. Geoid and Ellipsoid
15. Exercises

## 2. Field measurement

Are the plots where the map says, and is tree height as accurate as it can be?

### Designing a field plot network against a complete census: what the next plot buys and what a relocation error destroys

`06-plot-design.qmd`, 5,279 words.

1. Scope
2. Study Data
3. Stem Distribution
4. Sampling Frame
5. Estimator Performance
6. Sample Size
7. Design Requirements
8. Systematic Sampling
9. Stratification
10. Plot Relocation
11. Plot Dimensions
12. Conclusions
13. Exercises

### Deriving canopy height from airborne laser scanning: how much is the sensor and how much the analyst

`04-airborne-laser.qmd`, 3,761 words.

1. Scope
2. Introduction
3. Vertical Accuracy
4. Point Clouds
5. Ground Classification
6. Height Normalisation
7. Canopy Height Models
8. Window Size
9. Stem Density Checks
10. Height Metrics
11. Area-Based Inventory
12. Conclusions
13. Exercises

Still to write.
 
- Lidar processing from the author's lidar ebook, `lidar-forestry`.
- Lidar over a grid as an enhanced forest inventory for a large area.
- NEON permanent plots at Soaproot Saddle, with species and mapped stems under lidar.

## 3. Biomass

How much of the carbon stock is measurement, and how much is the model?

### Selecting an allometric equation and how model choice propagates into a reported carbon stock

`07-allometry.qmd`, 1,837 words.

1. Indirect Measurement
2. Equation Form
3. Equation Selection
4. Selection Cost
5. Extrapolation Risk
6. Generic Equations
7. Stand Aggregation
8. Exercises

### Predicting biomass wall to wall from lidar and optical metrics under spatially blocked cross-validation

`09-calibration-validation.qmd`, 1,736 words.

1. Scope
2. Study Data
3. In-Sample Error
4. Spatial Cross-Validation
5. Area of Applicability
6. Statistical Agreement

Still to write.
 
- Species equations against generic equations, with Jenkins and colleagues in California and Chave and colleagues in the tropics.
- Dry weight and wood density.
- Scaling biomass from plot to landscape.
- Tuning the model against the uncertainty measure until it passes the t-test.

## 4. Classification

Did the model classify the right area?

### Reading surface reflectance with Sentinel-2 data: what a spectral index can and cannot support

`02-reflectance.qmd`, 6,398 words.

1. Scope
2. Class Definitions
3. Introduction
4. Spectral Response
5. Reflectance Retrieval
6. Band Support
7. Index Construction
8. Class Separability
9. Atmospheric Sensitivity
10. Disturbance Signatures
11. Omission Cost
12. Conclusions
13. Exercises

### Estimating activity data from a probability sample where the classified map is a stratifier

`15-activity-data.qmd`, 2,400 words.

1. The Extent Term
2. Three Approaches
3. Scene Classification
4. Rare Class Sampling
5. Limits of Reweighting
6. Probability Surfaces
7. Sample Allocation
8. Exercises

Still to write.
 
- The land cover classifier itself, with forest types.
- Processing corrections that keep the data untainted.

## 5. Emissions

What were the baseline emissions, and what are the reporting emissions?

### Building a spatio-temporal data cube from optical records: phenological aliasing and the drifting acquisition date

`12-time-series.qmd`, 3,303 words.

1. Data Cubes
2. Cube Geometry
3. Seasonality and Noise
4. Sampling and Aliasing
5. Annual Compositing
6. Temporal Reduction
7. Trend Estimation
8. Event Detection
9. Tier 1 Emissions
10. Exercises

### Constructing a deforestation baseline with fixed reference periods, the ratchet and risk-weighted allocation

`17-baseline-modelling.qmd`, 2,288 words.

1. Baseline Accounting
2. Baseline and Forecast
3. Standard Requirements
4. Ratchet Mechanism
5. Uncertainty Discounting
6. Jurisdictional Allocation
7. Exercises

Still to write.
 
- The trained model applied backwards, one image a year.
- Splitting the series into baseline and reporting emissions.
- Deep learning on the time series.
- Radar, only if the optical series is poor.
- IPCC Tier 1 emissions for wildfire and for soils, drawing on the emission factors chapter.

## 6. Additionality

Would the carbon have been kept without the project?

Still to write.
 
- Net present value, with the price of carbon per tonne set against the price of wood over recent years.
- Cost of managing the site.
- Net present value as a fair estimate of what the project is worth today.
- What a sound valuation does for the market.
- Timber markets and carbon credit markets.
- Price changes over the last ten years.

## 7. Risk

Where is the emissions figure most likely to be wrong, or to be lost?

### Detecting change and attributing its agent with multispectral time series: bark beetle, wildfire and harvest

`11-disturbance-risk.qmd`, 3,036 words. Sections marked to write are planned and are described, not titled.

1. The risk check, and how it decides where an auditor samples. To write.
2. Disturbance Screening
3. Spectral Indices
4. Threshold Selection
5. Composite Construction
6. Radar for disturbance under cloud. To write.
7. Agent Attribution
8. Biotic risk, with beetles followed through a time series. To write.
9. Large wildfires and megafires as events of potential reversal. To write.
10. Intentional and unintentional reversals. To write.
11. Natural against human disturbance, the IPCC method in brief, with one graph and its theory. To write.
12. Feasible disturbance baselines, and projects that cannot stay above their baseline. To write.
13. Buffer pools, and whether a contribution is priced to cover the loss. To write.
14. Risk Mapping, with deforestation risk indexes
15. Leakage Belts
16. The risk rating a project accepts, and uncertainty as a penalty that rewards its own reduction. To write.
17. What risk does for the market, and the credit as a reliable asset. To write.
18. Exercises

## 8. Uncertainty

What is the total uncertainty, and is the inventory reproducible?

### Quantifying uncertainty and its cost: Monte Carlo propagation, registry deductions and the limits of a short record

`18-uncertainty.qmd`, 4,808 words.

1. Why Uncertainty Matters
2. Carbon Estimate
3. Sampling Error
4. Measurement Error
5. Cross-Validation
6. Monte Carlo Propagation
7. Conservative Estimates
8. Area-Adjusted Estimation
9. Reported and Adjusted
10. Registry Deductions
11. Exercises

Still to write.
 
- Uncertainty as the measure carried through allometry, emissions, additionality and risk.
- The deduction a project pays for uncertainty.
- Monte Carlo simulation of the total error.
- Natural variability, and how an ecosystem swings from year to year.
- Quality control in the field and in processing.
- Version control.

Total written, 39,499 words across eleven chapters.
