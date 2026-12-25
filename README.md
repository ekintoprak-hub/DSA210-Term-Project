# Three Cities, One Camera 📸
### What 17,196 photos say about how I see the places I live in and the places I visit

🌐 **[Open the interactive project website](https://ekintoprak-hub.github.io/DSA210-Term-Project/)** · the short visual version of this project, with interactive maps

Before my Erasmus I almost never took photos in Istanbul. Then I lived in Enschede (University of Twente)
and Venice (Venice International University), travelled to 25 countries, and came back as someone
who opened a photography account. In this project I use the metadata of my own iPhone photos to test
what really changed, and when.

![Photos per day at home, by month](figures/main_story.png)

## Key findings
| Question | Answer | Evidence |
|---|---|---|
| **1. Does my excitement fade during a trip?** | **No.** Day 5 of a trip has as many photos as day 1. | Spearman r = -0.06, p = 0.58 (84 trip days) |
| **2. Does knowing I will leave make a place new again?** | **Yes, over weeks.** In my last weeks in Venice I took about 13× more photos than in the middle weeks. Not on the last *day* of a trip (that is a travel day, and that result is not robust). | Mann-Whitney U, p_holm = 0.0003; P(last > middle) = 81% |
| **3. Does the place I live become invisible?** | **Yes.** On normal days in Enschede I took no photos 85% of the time. | Kruskal-Wallis across 4 places, p_holm = 1.8 × 10⁻¹⁷ |
| **4. Did Erasmus make me a photographer?** | **Yes.** Summers at home: 0.9 → 19.0 photos per day, and it lasted after I opened my photography account (June 2026). | Same season only, p_holm = 3.8 × 10⁻⁷; +18.1 photos/day, 95% CI [11.9, 25.0] |
| **ML: Can a model guess where I am from my camera habits?** | **Trips: yes. Which city I live in: no.** A normal day in Venice looks exactly like a normal day in Istanbul. | Random forest: 71.8% accuracy vs 62.5% baseline (5-fold CV) |

![Before vs after Erasmus](figures/before_after.png)

## How strong is the evidence?
I ran **11 planned tests**, so some could be significant just by chance. After **Holm's correction**,
4 results stay significant: the four places differ (Q3), more photos in summers after Erasmus (Q4),
the Venice ending effect (Q2), and higher aesthetic scores after Erasmus (but with a new phone).
Two results lose significance and I call them trends: fewer people in my home photos after Erasmus,
and fewer photos on the last day of a trip. For the strongest results I also report **effect sizes**
(probability of superiority) and **95% bootstrap confidence intervals**.

## More questions I explored
| Question | Answer | Evidence |
|---|---|---|
| **Do I photograph places or people?** | **Places.** On trips 93% of my photos have no faces. At home the share with people dropped after Erasmus (49.5% → 32.9% per day), but this is only a trend. | Mann-Whitney p = 0.015, p_holm = 0.107 |
| **What do I photograph?** | **Architecture.** About two thirds of my Erasmus photos are architecture; at home it went from 28% to 47% of photos. On an average day it did not change: the increase comes from days when I go out *to take photos*. | Apple scene labels; per day 26% vs 28%, p = 0.15 |
| **Did my photos get better?** | **After Erasmus, yes; after opening my account, no.** Aesthetic score per day 0.43 → 0.475, but I also got a new phone. With the same phone, before vs after my account: 0.475 → 0.478. | p_holm = 0.0008 vs p = 0.30 (same phone) |
| **Does a city get boring the second time?** | **Not for me.** In Amsterdam (5 visits) my photos per day went *up* until the 4th visit, when I saw Christmas there for the first time. | Case study, 9 visits, no test |
| **Did I start chasing golden hour?** | **No.** Golden hour photos stayed around 8–10% of my home photos. | Sunrise/sunset from `astral`, p = 0.083 |
| **Who did I travel with?** | Most photos when I travel **alone** (median 89.5/day vs 70 with family), but only a trend. | Kruskal-Wallis p = 0.112 |
| **Can I predict photos per trip day?** | **No.** Day number, trip length, weekend and company do not beat a simple average. It depends on *where* I am, not on the calendar. | Linear regression, 5-fold CV: MAE 55.2 vs baseline 51.9 |

Not every test was significant, and I report those too: a result that does not work is still a result.

## Every day in one picture
Each square is one day; darker means more photos. The dark streaks are trips, and the white months
before Erasmus show how invisible Istanbul was to me.

![Calendar heatmap](figures/calendar_heatmap.png)

## Where Erasmus took me
Each line is one trip from Enschede (blue) or Venice (orange), through the cities in the order I visited them.
From Enschede I made many long trips across Europe; from Venice most trips stayed inside Italy,
except the big Baltic and Nordic loop.

![Route map](figures/route_map.png)

🗺️ **Interactive maps** (open in your browser and hover over the lines to see the cities):
[Route map](https://ekintoprak-hub.github.io/DSA210-Term-Project/figures/route_map.html) ·
[Days per country](https://ekintoprak-hub.github.io/DSA210-Term-Project/figures/trip_map.html)

## What time of day?
On trips I photograph from the morning (peak 10:00–13:00), at home mostly in the afternoon and evening.

<img src="figures/clock_chart.png" width="500">

## Data
- **Source:** the databases of my own macOS Photos library (Photos.sqlite and the search index psi.sqlite).
- **What I used:** the time each photo was taken, the time zone, photo or video, the camera model,
  GPS (only to decide home vs abroad), the **number** of faces in each photo, Apple's scene labels
  (like "Building" or "Plant") and Apple's aesthetic scores (overall, composition, lighting, symmetry...).
- **Filtering:** I kept only photos taken with my own phones (iPhone 14 Plus and iPhone 16 Plus), so screenshots
  and photos sent by friends are removed. This left **17,196** photos and videos from June 2023 to November 2026.
- **Extra data I added:** my own lists of trips (dates, cities, countries, and who I travelled with),
  written from memory and checked against the photos. This gave **33 trips** with **59 stops**.

## Methods
1. **Extraction** (`notebooks/01_extract_data.ipynb`): SQL queries on the Photos databases, Apple time → local time,
   own-phone filter, home vs abroad, face counts, aesthetic scores, and scene labels grouped into 4 themes
   (architecture, art, nature, food).
2. **Analysis** (`notebooks/02_eda.ipynb`): one row per day; trip days vs normal days; life phases
   (Istanbul before, Twente, Venice, Istanbul after).
3. **Hypothesis tests:** my daily counts are very skewed (most days 0, some days 300+), so I used non-parametric
   tests: Mann-Whitney U, Kruskal-Wallis and Spearman correlation.
4. **Unit of analysis:** photos from the same day are not independent, so I test with **one value per day**.
   For the scene themes, photo-level and day-level results were different, and I report both.
5. **Seasonality check:** summers always have more photos, so for "before vs after" I compared the **same months**
   across years.
6. **Machine learning:**
   - *Classification:* home / exchange city / trip from 6 camera-habit features. I did **not** use GPS, country
     or time zone, because they would give away the answer (data leakage). Train/test split, baseline,
     decision tree, balanced class weights, random forest, confusion matrix, precision/recall/F1,
     5-fold cross-validation.
   - *Regression:* number of photos on a trip day from day number, trip length, first/last day, weekend
     and company. Linear regression vs a mean baseline, MAE and R² with 5-fold cross-validation.
7. **How strong is the evidence:** Holm correction for all 11 planned tests, effect sizes
   (probability of superiority = U / (n₁·n₂)) and 95% bootstrap confidence intervals (5,000 resamples).
   For golden hour I calculated the real sunrise and sunset for every day with the `astral` library.

## Privacy
My raw data (photo databases, GPS coordinates, face counts, labels, scores) is **not** in this repository.
It stays in `data/private/`, which is in `.gitignore`. Only aggregated results (per day, month, group or country)
are shown. For faces I only use the **number** of faces, never who the people are. I did not print names or places
from Apple's search index. The maps use public city-centre coordinates, not my GPS data.

## Limitations
- This is **one person's** data, so the results are about me, not about all exchange students.
- I switched to a newer phone (iPhone 16 Plus) in February 2025, which might have made taking photos more fun
  and might detect faces, scenes and aesthetics differently.
- The tests show differences, but they do not prove that Erasmus *caused* them.
- In my first week in Venice (12-17 February 2025) my family was visiting during the Carnival, which partly
  explains why my first weeks there had many photos.
- Trips inside Turkey are counted as "home".
- My trip lists and the "who I travelled with" information are written from memory (but checked against the photo dates).
- Apple's face counts, scene labels and aesthetic scores come from Apple's own models, so they can be wrong
  (for example, a statue can count as a face). The themes also depend on which labels I put in each theme.
- In machine learning I split days randomly, but days from the same trip are similar, so the results
  may be a little too optimistic. Splitting by trip or by time would be a stricter test.

## How to run
1. Install the libraries: `pip install -r requirements.txt`
2. Run `notebooks/01_extract_data.ipynb`, then `notebooks/02_eda.ipynb`.

My raw data is private, so the notebooks will not run on another computer without your own Photos library.
All outputs (tables and charts) are saved in the notebooks, so you can read the full analysis on GitHub.

## Repository structure
```
notebooks/
  01_extract_data.ipynb   # from the Photos database to clean tables
  02_eda.ipynb            # analysis, tests, machine learning, charts
figures/                  # charts and interactive maps used in this README
data/private/             # raw data, NOT uploaded (in .gitignore)
requirements.txt          # libraries I used
```