# GapFiller Phenology

GapFiller Phenology turns a dated series of observations, such as satellite NDVI or daily gross primary production, into a daily curve and estimates when the main season begins and ends.

## How the tool works

1. **Read a date and a value from each CSV row.** Select the two columns in the browser. The tool can also recognize a day-of-year column. Process each site or variable as its own series.
2. **Fill gaps with straight lines.** Missing days between observations receive values interpolated from the observations on either side. The daily series starts at the first observation and ends at the last observation.
3. **Smooth the daily curve.** A centered moving average replaces each daily value with the mean of its neighbors and itself. Repeated passes reduce short-lived fluctuations. At the edges, the tool uses the values available inside the window. The controls default to a five-day window and 20 passes.
4. **Find one peak-centered season per eligible calendar year.** The tool sums the smoothed values for the year and starts a window at that year’s highest daily value. It grows the window one day at a time, choosing the larger of the two neighboring values at each step. When the window sum first exceeds the chosen percentage of the annual sum, its first and last dates are the start of season (SOS) and end of season (EOS). Growing-season length (GSL) is the difference between those dates in days. The window can extend into an adjacent year when the input series provides those dates.

The default sum threshold is 99%. The tool skips years with less than 90% daily coverage after interpolation or a nonpositive annual sum. Coverage therefore includes filled days. The output describes activity in the selected variable, and season dates can change with the smoothing settings, long gaps, or multiple peaks.

## Run the tool

Open [vegetation_gap_filler_v3.html](vegetation_gap_filler_v3.html) in a browser. The page loads Chart.js and Papa Parse from a CDN. Choose a CSV with headers, select the date and value columns, set the smoothing and season threshold, then process the series. Inspect the original points, daily curves, and cumulative-sum chart before downloading the processed CSV. For comparisons across sites or years, record the input variable, window size, iteration count, and threshold.
