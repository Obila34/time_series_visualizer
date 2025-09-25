# Time Series Visualizer

[![GitHub Repository](https://img.shields.io/badge/GitHub-Obila34%2Ftime_series_visualizer-blue?logo=github)](https://github.com/Obila34/time_series_visualizer)

## Overview

**Time Series Visualizer** is a Jupyter Notebook project designed to analyze and visualize time series data, specifically daily page views from the freeCodeCamp Forum. The notebook demonstrates essential techniques for cleaning data and generating insightful visualizations to explore trends and seasonality.

## Features

- **Data Cleaning**: Filters outliers using quantiles to ensure robust analysis.
- **Line Plot**: Visualizes daily trends of page views over time.
- **Bar Plot**: Displays average monthly page views grouped by year for easy comparison.
- **Box Plots**: 
  - Year-wise box plot for trend analysis.
  - Month-wise box plot to highlight seasonal patterns.

## Usage

1. **Prerequisites**
   - Python 3.x
   - Jupyter Notebook
   - Required libraries: `pandas`, `seaborn`, `matplotlib`

2. **Setup**
   - Clone the repository:
     ```bash
     git clone https://github.com/Obila34/time_series_visualizer.git
     ```
   - Navigate to the project directory and launch Jupyter Notebook:
     ```bash
     cd time_series_visualizer
     jupyter notebook
     ```

3. **Data File**
   - Ensure you have the dataset `fcc-forum-pageviews.csv` in the project directory.  
     The notebook expects this CSV file with a `date` column and a `value` column.

4. **Run Notebook**
   - Open `time_series_visualizer.ipynb` in Jupyter and execute the cells sequentially.

## Example Plots

- **Line Plot**: Shows the overall trend in daily page views.
- **Bar Plot**: Highlights monthly averages for each year.
- **Box Plots**: Reveal yearly and monthly distribution and outliers.

## Requirements

Install required Python packages if not already available:
```bash
pip install pandas seaborn matplotlib
```

## License

This project currently does not specify any license. Please contact the repository owner for information on usage rights.

## Author

- [Obila34](https://github.com/Obila34)

---

*For questions or contributions, please open an issue or pull request on GitHub.*