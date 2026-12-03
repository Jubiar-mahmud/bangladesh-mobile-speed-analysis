# Bangladesh Mobile Internet Speed Analysis

How fast is mobile internet in each of Bangladesh's 64 districts? I used Ookla's open speed-test data, SQL (DuckDB) and Python to answer that, and to find out where the country's connection is weakest.

🗺️ **[Open the interactive map](https://jubiar-mahmud.github.io/bangladesh-mobile-speed-analysis/bd_speed_map.html)** (hover over a district to see its numbers)

![District map of median mobile download speed](images/map_preview.png)

---

## Key findings

1. **National average: 35.2 Mbps download, 15.9 Mbps upload, 32 ms latency**, based on 53,125 speed tests in 64 districts (Q1 2025). Ookla's published national median is about 31 Mbps. My number is higher because I calculated an average, and a few very fast spots pull an average up.
2. **The fastest districts form a belt along the east of the country.** Comilla, Chandpur, Feni and Chittagong (Chattogram division) and Maulvibazar (Sylhet division) are in the top 10 whether you rank by average or by median.
3. **Dhaka is only average.** It has 27% of all tests (14,377) but a speed of 34.8 Mbps, almost exactly the national figure. Gazipur, next door, is faster (38.2 Mbps).
4. **Narayanganj is a surprise.** It is an industrial hub beside Dhaka, but its median speed is only 23.3 Mbps, in the slowest fifth of the country.
5. **Slow districts are mostly at the edges of the country**: the far north, the south-west coast (Bagerhat is slowest at 23.7 Mbps average), the haor area and the south-east hills.
6. **The fastest district is about 2.6× faster than the slowest** on average speed (Maulvibazar 60.7 Mbps vs Bagerhat 23.7 Mbps).
7. **Speeds rose about 2.5× in three years**, from 14.2 Mbps (Q1 2022) to 35.2 Mbps (Q1 2025), but growth is slowing: +55%, then +38%, then +16% a year.
8. **The east overtook the west.** In 2022, Khulna was the fastest division (16.9 Mbps) and Chittagong one of the slowest (11.9 Mbps). By 2025, Chittagong (39.1) and Sylhet (39.4) were the fastest, and Khulna had grown the least of any division (1.9×).

---

## Data

| Source | What it gives | Link |
|---|---|---|
| Ookla Open Data, mobile, Q1 2025 | Average download, upload and latency for small map tiles (roughly 600 m × 600 m), plus the number of tests and devices | [ookla/ookla-open-data](https://github.com/teamookla/ookla-open-data) |
| geoBoundaries, Bangladesh ADM2 | Official outlines of the 64 districts | [geoboundaries.org](https://www.geoboundaries.org) |

Each row in the Ookla file is one tile. A tile's location is stored as text, for example `POLYGON((90.41 23.81, ...))`.

---

## Method

1. **Load the world file with DuckDB.** I queried the Parquet file straight from Ookla's server, without downloading it first.
2. **Pull out coordinates.** I used a regular expression to read each tile's longitude and latitude from the polygon text.
3. **First filter: a rectangle around Bangladesh.** This turned out to be wrong (see Challenges).
4. **Second filter: real district borders.** I did a spatial join with GeoPandas, which keeps a tile only if it lies *inside* a district outline and labels it with that district's name.
5. **Weighted average.** A tile with 500 tests should count more than a tile with 1 test, so I weighted each tile by its number of tests:
   `SUM(avg_d_kbps * tests) / SUM(tests) / 1000` (in Mbps).
6. **Rank districts.** I grouped by district and kept only districts with at least 100 tests (`HAVING SUM(tests) >= 100`), because tiny samples give unreliable results.
7. **Robustness check.** I ranked the districts a second way, by the median tile speed, to see which results hold up when outliers are ignored.
8. **Map.** I built an interactive choropleth map with Folium, coloured by median speed in five equal-sized groups (quintiles).

---

## Challenges (and how I fixed them)

### 1. My first answer was 130.7 Mbps, and it was wrong
After filtering with a simple rectangle around Bangladesh, I got an average of 130.7 Mbps, about four times higher than Ookla's published figure. I grouped the tiles by location to find out why. The rectangle included Kolkata, India (77,997 tests at 167.2 Mbps), plus large parts of north-east India and Myanmar: **about 80% of the tests in the rectangle were outside Bangladesh.** Switching to real district borders fixed it.

| Step | Download speed | Tests |
|---|---|---|
| Rectangle (wrong) | 130.7 Mbps | 268,582 |
| Real district borders (correct) | 35.2 Mbps | 53,125 |

**Lesson:** always compare your result with an official source before you trust it.

### 2. Negative latitudes broke my regular expression
My first pattern did not handle the minus sign, so tiles south of the equator (for example in Indonesia) failed to parse. I fixed it with `-?` in the pattern and `TRY_CAST`, which returns an empty value instead of crashing.

### 3. One district's average was driven by a few tiles
Maulvibazar ranked #1 at 60.7 Mbps, but two of its tiles measured 237.3 and 109.9 Mbps while most were between 10 and 47 Mbps. Without its top three tiles it falls to about 46 Mbps. That is still fast, but it shows why I also ranked by median.

### 4. The first map file was 82.5 MB
The district borders were extremely detailed, and the map stored them twice. I simplified the borders to about 500 m precision and merged the two layers into one, which brought the file down to **502 KB** (about 160× smaller).

---

## Results

### Top 10 by median speed (districts with ≥ 100 tests)

| District | Tests | Average (Mbps) | Median (Mbps) |
|---|---|---|---|
| Meherpur* | 124 | 51.6 | 43.3 |
| Chandpur | 418 | 48.1 | 36.1 |
| Comilla | 2,086 | 42.1 | 35.0 |
| Maulvibazar | 297 | 60.7 | 33.9 |
| Chittagong | 3,687 | 41.1 | 33.3 |
| Jhalokati | 272 | 34.1 | 32.4 |
| Shariatpur | 165 | 39.1 | 31.9 |
| Habiganj | 326 | 40.3 | 31.8 |
| Feni | 469 | 41.0 | 31.0 |
| Brahamanbaria | 1,098 | 38.1 | 30.6 |

\*Small sample: treat it as promising but uncertain.

### Slowest 10 by average speed

| District | Tests | Average (Mbps) |
|---|---|---|
| Bagerhat | 524 | 23.7 |
| Narail | 160 | 24.5 |
| Sherpur | 116 | 26.2 |
| Cox's Bazar | 1,305 | 26.5 |
| Rangpur | 804 | 27.0 |
| Lalmonirhat | 526 | 27.5 |
| Naogaon | 425 | 27.6 |
| Barguna | 324 | 28.7 |
| Jessore | 999 | 28.7 |
| Nilphamari | 340 | 28.7 |

### Trend: Q1 of each year, 2022–2025

![National trend](images/trend.png)

| Year | Tests | Tiles | Average (Mbps) | Median tile (Mbps) | Change in average |
|---|---|---|---|---|---|
| 2022 | 121,199 | 22,961 | 14.2 | 9.8 | – |
| 2023 | 117,140 | 24,989 | 22.0 | 15.9 | +55% |
| 2024 | 71,936 | 16,731 | 30.3 | 23.7 | +38% |
| 2025 | 53,125 | 13,325 | 35.2 | 27.4 | +16% |

The median grew faster than the average (2.8× vs 2.5×), so speeds are spreading more evenly, not only rising at the top.

### The east overtook the west

![Division speeds 2022 vs 2025](images/division_flip.png)

| Division | 2022 (Mbps) | 2025 (Mbps) | Times faster |
|---|---|---|---|
| Chittagong | 11.9 | 39.1 | 3.3 |
| Sylhet | 13.2 | 39.4 | 3.0 |
| Barisal | 11.7 | 33.7 | 2.9 |
| Mymensingh | 12.6 | 30.5 | 2.4 |
| Rajshahi | 15.0 | 34.9 | 2.3 |
| Dhaka | 15.6 | 34.8 | 2.2 |
| Rangpur | 14.4 | 30.0 | 2.1 |
| Khulna | 16.9 | 32.8 | 1.9 |

Two effects are visible. Divisions that started slow mostly grew faster (catch-up). But Chittagong and Sylhet did more than catch up: they overtook every other division. Mymensingh also started slow and is still near the bottom. At district level, the biggest improvers (Maulvibazar, Chandpur, Rangamati, Noakhali, Khagrachhari) are all in the east, and the smallest (Bagerhat, Narail, Naogaon, Lalmonirhat) are all in the west. This data shows *what* changed, not *why*; uneven network upgrades are one possible explanation.

### Map colour groups (median Mbps)

`19.3 – 23.1 – 26.1 – 28.0 – 30.1 – 43.3`

The three middle groups are only 2–3 Mbps apart, so the clearest signal is the contrast between dark green and red.

---

## Limitations

- **People choose to run speed tests.** Users often test when the internet feels slow, or when they have just got a new phone, so the data may not represent everyone.
- **Small samples.** Districts with only a few hundred tests can change a lot from a handful of tiles.
- **One quarter per year.** Each year uses January–March only.
- **The sample is shrinking.** Tests fell from 121,199 (2022) to 53,125 (2025) and tiles from 22,961 to 13,325, although all 64 districts are covered every year.
- **Border mismatch.** geoBoundaries' district and division outlines don't line up perfectly, so one district initially matched no division. I assigned it to the nearest division.
- **No operator breakdown.** Ookla's open data does not say which operator (Grameenphone, Robi, Banglalink, Teletalk) each test used.
- **Cause is not proven.** For example, Dhaka may be average because of network congestion, but this data cannot show that directly.

---

## Tools

`Python` · `DuckDB (SQL)` · `GeoPandas` · `Folium` · `pandas` · `Google Colab`

## How to run it

1. Open `bd_speed_analysis.ipynb` in Google Colab.
2. Click **Runtime → Run all**. The Ookla file is read directly from the internet, so you don't need to download anything.

## Next steps

- [x] Compare 2022–2025: is Bangladesh getting faster?
- [ ] Cell coverage vs speed (OpenCelliD): does 4G cell density explain the east–west flip?
- [ ] Urban vs rural: how much faster are city tiles?
- [ ] One-page PDF report

---

**Author:** Jubiar Al Mahmud Prince, EEE graduate (CUET)
[GitHub](https://github.com/Jubiar-mahmud)

*Data: Speedtest® by Ookla® Global Fixed and Mobile Network Performance Maps, licensed under CC BY-NC-SA 4.0. District boundaries: geoBoundaries.*
