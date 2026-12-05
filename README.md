# Household Power Consumption EDA

Exploratory analysis of one household's electricity use, recorded minute by minute (UCI "Individual household electric power consumption" dataset, about 2 million rows). The analysis focuses on 1–2 February 2007.

**Author:** [Raghda Al-Taei](https://www.linkedin.com/in/raghda-merry-al-taei-030738120)

## Charts
| Script | Chart |
|---|---|
| `plot1.R` | Distribution of global active power (histogram) |
| `plot2.R` | Global active power over time |
| `plot3.R` | Energy sub-metering by area (kitchen, laundry, water heater and air conditioning) |
| `plot4.R` | Four-panel dashboard: active power, voltage, sub-metering and reactive power |

## Approach
- Read the semicolon-separated file with `?` treated as missing.
- Filter to the two target days, drop incomplete rows, and combine the date and time into a single timestamp.
- Build each chart with base R graphics and save it as a PNG.

## How to run
Download `household_power_consumption.txt` from the UCI Machine Learning Repository into the repository folder, then:
```r
source("plot4.R")
```

**Tools:** R · base graphics
