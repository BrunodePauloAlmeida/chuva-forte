# Roadmap

## Where this is going

The reference record of rain in Rio and what it does to the streets: clean readings, maps between gauges, return periods for every storm, and thresholds that tell each bairro how much rain it can take.

## Constraints

- The workspace desktop has no internet. The Data.Rio tables are exported from BigQuery and uploaded in a session; until then, everything runs on generated gauge series in the same columns.
- No machine learning. Fits are classical statistics; impact thresholds are explicit rules.
- About 4 CPU cores and 16 GB: 29 million 15-minute readings must load and be checked in minutes.

## Phases

### 1. Readings and quality
- [ ] Loaders for every gauge network, one time base, station metadata with elevation
- [ ] Quality rules: stuck values, spikes, negative or impossible values, gaps, duplicates, clock shifts, impossible dates, disagreement with neighbours
- [ ] Generated series with planted faults; detection report per rule
- [ ] Quality report on the real record, per gauge and year

### 2. Rain between the gauges
- [ ] Inverse-distance weighting as the baseline
- [ ] Ordinary kriging with an empirical variogram fitted per storm; fallback when a storm has too few wet gauges
- [ ] Leave-one-gauge-out scoring for every method
- [ ] City grid per 15-minute step and accumulated totals by bairro

### 3. Intensity-duration-frequency
- [ ] Annual maxima per gauge for 15 min, 30 min, 1 h, 2 h, 4 h, 6 h, 12 h and 24 h
- [ ] GEV and Gumbel fits with goodness-of-fit tests; bootstrap confidence intervals
- [ ] Return period of every recorded storm at every gauge

### 4. Storm catalogue
- [ ] Event segmentation across gauges (dry-gap rule)
- [ ] Peak, volume, wet area, duration; path of the heaviest cell
- [ ] Catalogue file and ranking by return period

### 5. Rain to impact
- [ ] COR flooding and fallen-tree occurrences and 1746 drainage requests matched to bairro and street segment
- [ ] Preceding-rain windows (15 min to 96 h) for each impact, from the rain field
- [ ] Threshold rules by bairro; hit rate and false-alarm rate on years left out

### 6. Storm explorer
- [ ] Replay of any storm: rain field, gauges, impacts over time
- [ ] IDF and threshold panels per bairro

## Done means

- Each quality rule catches at least 95% of planted faults on generated series with at most 1% false flags. The rules run over the full 15-minute record in under 10 minutes.
- Kriging beats inverse-distance weighting on leave-one-gauge-out error in at least 70% of the 200 largest storms. The median error is reported per storm.
- GEV fits on synthetic series recover known 10-year return levels within 10% in at least 90% of 1,000 trials. Every real gauge with at least 15 years of data has IDF curves with confidence intervals.
- The storm catalogue covers every event since 1997, and the totals per event equal the sum of the readings (checked for every event).
- Threshold rules, set on part of the years and scored on the rest, report hit and false-alarm rates for every bairro with at least 20 impacts.
- A full rebuild from raw files is reproducible: same inputs, same outputs, byte for byte.

## Open decisions

- Dry-gap length that separates two storms.
- Minimum number of wet gauges for kriging.
- Which years are held out for the threshold check.
- How to treat gauges that changed site or network.

## Later

- Comparing the record with published IDF equations for the city.
- Tide level as a second factor for coastal flooding.
