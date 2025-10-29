# citibike-activity-heatmap
Heatmap visualization of Citi Bike usage and rebalancing activity across New York City based on their 2019 data, created in R Markdown.
1. Overview:
I recreated a heatmap of Citi Bike station activity and rebalancing patterns in New York City using September 2019 trip data. The visualization is inspired by the Center for Spatial Research’s 2013 “Hourly Activity and Balance” graphic but applies the method to a newer dataset.

2. Data & preparation:
Pulled the September 2019 Citi Bike trips CSV and cleaned column names.
Removed rows with missing station names and kept stations that appear as both start and end points.
Reshaped to a station-hour event view with pivot_longer(), then extracted day and hour from timestamps using lubridate.
Aggregated to station × hour and computed two daily-average measures:
  activity: average count of station events per day at that hour,
  balance: average (starts − ends) per day at that hour.
Ordered stations by their maximum activity to cluster high-traffic locations.

3. Encoding & visualization
Mapped hour (x) and station (y) via position.
Encoded overall activity with luminance (brighter = busier), using a √(activity) transform to soften extremes.
Encoded imbalance direction with hue (blue ≈ origins, red ≈ destinations) and imbalance magnitude with saturation, modulated by both balance and activity so vivid color appears only where usage and imbalance are strong.
Rendered a tile heatmap in ggplot2 (geom_tile) using HCL color space and exported the figure.

4. Notes
Unlike the CSR example, this version uses all days in Sept-2019 (not weekdays only), so patterns reflect full weekly rhythms.
The station ordering by activity helps reveal operational hotspots for potential rebalancing focus.
