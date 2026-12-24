# Three Cities, One Camera 📸
### What 17,196 photos say about how I see the places I live in and the places I visit

Before my Erasmus I almost never took photos in Istanbul. Then I lived in Enschede (University of Twente)
and Venice (Venice International University), travelled to 25 countries, and came back as someone
who opened a photography account. In this project I use the metadata of my own iPhone photos to test
what really changed, and when.

![Photos per day at home, by month](figures/main_story.png)

## Key findings
| Question | Answer | Evidence |
|---|---|---|
| **1. Does my excitement fade during a trip?** | **No.** Day 5 of a trip has as many photos as day 1. | Spearman r = -0.06, p = 0.58 (84 trip days) |
| **2. Does knowing I will leave make a place new again?** | **Yes, over weeks.** In my last weeks in Venice I took about 13× more photos than in the middle weeks. But not on the last *day* of a trip (that is a travel day). | Mann-Whitney U, p = 0.00003 (weeks); last trip day lower, p = 0.025 |
| **3. Does the place I live become invisible?** | **Yes.** On normal days in Enschede I took no photos 85% of the time. | Kruskal-Wallis across 4 places, p = 1.6 × 10⁻¹⁸ |
| **4. Did Erasmus make me a photographer?** | **Yes, and it lasted after I opened my photography account (June 2026).** Summers at home: 0.9 → 19.0 photos per day. | Mann-Whitney U (same season only), p = 0.00000004 |
| **ML: Can a model guess where I am from my camera habits?** | **Trips: yes. Which city I live in: no.** A normal day in Venice looks exactly like a normal day in Istanbul. | Random forest: 71.8% accuracy vs 62.5% baseline (5-fold CV) |

## Every day in one picture
Each square is one day; darker means more photos. The dark streaks are trips, and the white months
before Erasmus show how invisible Istanbul was to me.

![Calendar heatmap](figures/calendar_heatmap.png)

An interactive map of the days I spent in each country is in [`figures/trip_map.html`](figures/trip_map.html).

## Data
- **Source:** the database of my own macOS Photos library (Photos.sqlite).
- **What I used:** the time each photo was taken, the time zone, photo or video, the camera model and GPS (only to decide home vs abroad).
- **Filtering:** I kept only photos taken with my own phones (iPhone 14 Plus and iPhone 16 Plus), so screenshots and photos sent by friends are removed. This left **17,196** photos and videos from June 2023 to November 2026.
- **Extra data I added:** my own lists of trips (dates, cities, countries), written from memory and checked against the photos. This gave **33 trips** with **59 stops**.

## Methods
1. **Extraction** (`notebooks/01_extract_data.ipynb`): SQL query on the Photos database, Apple time → local time, own-phone filter, home vs abroad.
2. **Analysis** (`notebooks/02_eda.ipynb`): one row per day; trip days vs normal days; life phases (Istanbul before, Twente, Venice, Istanbul after).
3. **Hypothesis tests:** my daily counts are very skewed (most days 0, some days 300+), so I used non-parametric tests: Mann-Whitney U, Kruskal-Wallis and Spearman correlation.
4. **Seasonality check:** summers always have more photos, so for "before vs after" I compared the **same months** across years.
5. **Machine learning:** classify each day as *home*, *exchange city* or *trip* from 6 camera-habit features (number of photos, share of videos, first and last hour, active hours, weekend). I did **not** use GPS, country or time zone, because they would give away the answer (data leakage). Train/test split, baseline, decision tree, random forest, confusion matrix, precision/recall/F1, 5-fold cross-validation.

## Privacy
My raw data (photo database, GPS coordinates) is **not** in this repository. It stays in `data/private/`, which is in `.gitignore`. Only aggregated results (per day, month or country) are shown. I do not use any information about other people in my photos.

## Limitations
- This is **one person's** data, so the results are about me, not about all exchange students.
- I switched to a newer phone (iPhone 16 Plus) in February 2025, which might have made taking photos more fun.
- The tests show differences, but they do not prove that Erasmus *caused* them.
- Trips inside Turkey are counted as "home".
- My trip lists are written from memory (but checked against the photo dates).

## Repository structure
```
notebooks/
  01_extract_data.ipynb   # from the Photos database to a clean table
  02_eda.ipynb            # analysis, tests, machine learning, charts
figures/                  # charts used in this README
data/private/             # raw data, NOT uploaded (in .gitignore)
```
