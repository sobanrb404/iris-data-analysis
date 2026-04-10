# Iris Data Analysis

A comprehensive exploratory data analysis (EDA) of the Iris dataset using Python.

## Project Overview

This project performs an in-depth analysis of the classic Iris dataset, which contains measurements of iris flowers across different species. The analysis includes data exploration, statistical summaries, and visualizations to understand the relationships between features and species.

## Dataset

- **Source**: iris.csv
- **Records**: 150 observations
- **Features**: 5 columns
  - `sepal-length`: Length of the sepal (in cm)
  - `sepal-width`: Width of the sepal (in cm)
  - `petal-length`: Length of the petal (in cm)
  - `petal-width`: Width of the petal (in cm)
  - `species`: Species of iris (Setosa, Versicolor, Virginica)

## Analysis Sections

### 1. Data Loading & Exploration
- Import necessary libraries (Pandas, Matplotlib, Seaborn)
- Load the iris dataset from CSV
- Display basic dataset information

### 2. Data Inspection
- Check dataset dimensions (150 rows × 5 columns)
- Display column names
- Preview first 5 rows

### 3. Data Summary
- View dataset info (data types, non-null counts, memory usage)
- Generate statistical summary (mean, std, min, max, quartiles)

### 4. Data Visualization
- **Scatter Plots**: Compare relationships between features
  - Petal length vs petal width
  - Sepal length vs sepal width
- **Histograms**: Visualize the distribution of numeric features
- **Box Plots**: Compare feature distributions across iris species

## Requirements

The project uses the following Python libraries:
- pandas
- matplotlib
- seaborn

See `requirements.text` for specific versions.

## Usage

To run the analysis:

1. Ensure you have Python 3 installed with the required libraries
2. Open `analysis.ipynb` in Jupyter Notebook or JupyterLab
3. Run all cells to execute the complete analysis

## Files

- `analysis.ipynb` - Main Jupyter notebook containing all analysis and visualizations
- `iris.csv` - Dataset file
- `requirements.text` - Python dependencies
- `README.md` - This file

## Key Insights

This analysis provides insights into:
- Feature distributions across iris species
- Relationships and correlations between measurements
- Species-specific characteristics that could be used for classification
- Statistical properties of the iris dataset
