# Global Airports Dataset Analysis

## Overview
This project explores a global airports dataset with ~6,400 records. It highlights key patterns like missing data, city with most airports, global locations, time zone distribution, and UTC offset distribution.

## Dataset
- 13 columns include: AirportName, IATA, ICAO, TimeZone, City_Name, City_IATA, UTC offsets, Country codes, and geographic coordinates.

## Steps
1. **Missing Data Handling**  
   - Created flags for missing IATA/ICAO codes.  
   - Filled missing values with `MISSING`, 0, or the mode.

2. **Top Cities**  
   - Identified top 10 cities with most airports using bar chart.

3. **Global Distribution**  
   - Plotted airport locations (longitude vs latitude).

4. **Time Zone Analysis**  
   - Showed top time zones by airport count.

5. **UTC Offset Distribution**  
   - Displayed distribution of airport UTC offset hours.

6. **Country Filter Example**  
   - Filtered airports in Sudan for demonstration.

## Visuals Included :
- Bar chart: Top 10 country by airport count.
- Bar chart: Top 10 cities by airport count.  
- Scatter map: Global airport locations.  
- Bar chart: Leading time zones.
- Histogram: UTC offset hours distribution.
