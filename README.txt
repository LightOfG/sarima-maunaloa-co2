# SARIMA on Mauna Loa Monthly CO₂

    A compact, reproducible walkthrough of seasonal time series forecasting on the Mauna Loa monthly CO₂   series using SARIMA.  

# Dataset

- Source: NOAA Global Monitoring Laboratory — CO₂ Trends  
  Data page: https://gml.noaa.gov/ccgg/trends/data.html  
- Notes: The CSV contains comment lines starting with `#`. When loading with pandas, pass `comment="#"`.
- Target column: `average` (ppm). Missing values may be marked with sentinels (e.g., `-99.99`), which are     mapped to `NaN`.

# Method & Learning Resources:
    This project draws on concepts learned from DataCamp’s time series courses. I also received general assistance from ChatGPT.