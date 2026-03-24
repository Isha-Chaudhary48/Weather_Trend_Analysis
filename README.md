# Weather Trend Analysis

## Overview
Weather Trend Analysis studies past and current weather data—such as temperature, rainfall, wind speed, and pressure—to identify patterns, seasonal changes, and anomalies. This helps in forecasting, planning, and preparing for extreme weather events.

## Features
- Analyze temperature trends over time
- Detect rainfall patterns and anomalies
- Examine wind speed and direction trends
- Visualize data with charts and graphs (line plots, scatter plots, heatmaps)
- Generate insights for forecasting and planning

## Dataset
The analysis uses weather datasets containing the following columns:
- `date` – Date of the observation
- `city` – City/location
- `temperature_c` – Recorded temperature in Celsius
- `feels_like_c` – Feels-like temperature
- `temp_min_c`, `temp_max_c` – Minimum and maximum temperatures
- `pressure` – Atmospheric pressure
- `visibility_km` – Visibility in kilometers
- `wind_speed_kmph` – Wind speed
- `wind_direction` – Wind direction
- `weather_condition` – Weather description (sunny, rainy, cloudy, etc.)
- `precipitation_mm` – Rainfall in mm
- `cloud_cover` – Cloud coverage percentage
- `uv_index` – UV index
- `day` – Day of the week
- 
## Tools & Libraries
- Python
- Pandas – for data manipulation
- NumPy – for numerical operations
- Seaborn & Matplotlib – for visualization
- Jupyter Notebook – for coding and documentation
- 
## Data Cleaning / Preprocessing
Data preprocessing steps included:
Handling missing values
Filtering by city/state for focused analysis
Converting date column to datetime type
Adding derived columns like month or year if needed

## Conclusion
This project demonstrates the process of analyzing weather trends using Python and visualization techniques. While the dataset may not perfectly reflect real-world conditions, it provides valuable practice in data preprocessing, EDA, and plotting. The workflow can be applied to real-world weather datasets for more accurate insights.”
## Installation
1. Clone this repository:
```bash
git clone https://github.com/Isha-Chaudhary48/Weather_Trend_Analysis
