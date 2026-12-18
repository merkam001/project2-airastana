# Air Astana Group: is the engine repair queue the bottleneck of the peak-season schedule?

Data Analytics Project 2, Task 2. Individual work. All data is **real and public** (no simulated rows): 2,053 reviews from Google Play.

| File | What it is |
|---|---|
| `memo.pdf` | 1-page memo: problem, bottleneck, H1, H0, result, advice |
| `data_raw.csv` | 2,053 reviews as downloaded on 2026-12-18 (personal data removed) |
| `data_clean.csv` | 2,053 rows x 20 columns, cleaned |
| `analysis.ipynb` | download, cleaning, tests, charts (run it to get every file again) |
| `data_note.pdf` | sources, what is in the data, what is missing, bias, data dictionary |
| `data_dictionary.csv`, `cleaning_log.csv`, `results.csv` | dictionary, cleaning steps with row counts, test results |

## 1. Problem (with facts)
Air Astana Group made a net loss of $2.7m in 9M 2026 vs a $31.2m profit in 9M 2025; in 2025, 22 unscheduled engine removals grounded up to 13 aircraft in peak season and cut Q3 earnings by about $24m.

**What we want to find:** whether the engine shortage, and not something else, is the step that limits the schedule, measured by the
share of passenger reviews about cancellations and delays in the worst grounding period (Jul-Sep 2025) vs the same months of 2026.

## 2. Process map and bottleneck
![process map](process_map.png)

The Pratt & Whitney GTF engine repair queue: a removed engine is off-wing about 18 months, so the A320neo fleet waits for engines, not for passengers. Fuel was ruled out: 75% of fuel is now bought in Kazakhstan.

## 3. Possible reasons (most likely first)
1. **Engine repair queue** (chosen): too few spare engines and an ~18-month shop turnaround ground A320neo aircraft in peak season.
2. **Fuel cost abroad**: ruled out as the main reason, 75% of fuel is already bought in Kazakhstan.
3. **Tenge exchange rate**: affects profit, not how many aircraft can fly.
4. **Crew or airport slot limits**: the next constraint to test after engines.

## 4. Hypotheses (written before the data was downloaded)
**H1.** Were disruption complaints more frequent in the 2025 peak, when engine groundings were at their worst?  
- H0: The share of reviews about cancellations/delays is the same in Jul-Sep 2025 and in Jul-Sep 2026.  
- H1: The share is higher in Jul-Sep 2025 (up to 13 aircraft grounded) than in Jul-Sep 2026 (about 60% fewer groundings).  
- Test: chi-square (2x2); Fisher's exact test if an expected count is below 5

**H2.** Do passengers rate the airline lower in the peak season, when the fleet is short of engines?  
- H0: The average star rating is the same in the peak season (Jun-Sep) and in the off-peak season (Oct-May).  
- H1: The average rating is lower in the peak season.  
- Test: Welch t-test (two means, unequal variances)

**H3.** Does FlyArystan (whose A320neos were grounded first) get more disruption complaints than Air Astana?  
- H0: The share of reviews about cancellations/delays is the same for FlyArystan and Air Astana.  
- H1: The share is higher for FlyArystan.  
- Test: chi-square (2x2)

## 5. Results (alpha = 0.05)
- **H1:** Jul-Sep 2025: 2.0% of 51 reviews vs Jul-Sep 2026: 2.3% of 43 (-0.4 pp), Fisher's exact, p = 1.0000 -> H0 not rejected
- **H2:** Peak (Jun-Sep): 2.36 stars (n=671) vs Off-peak (Oct-May): 2.59 stars (n=1382) (-0.23), Welch t = -2.80, p = 0.0052 -> H0 rejected
- **H3:** FlyArystan: 3.7% of 1221 reviews vs Air Astana: 1.7% of 832 (+2.0 pp), chi-square, p = 0.0113 -> H0 rejected

![monthly](chart_monthly_disruption.png)

## 6. Advice
The groundings are confirmed by the company's own filings, but app reviews do not show them: only 2.9% of reviews mention a cancellation or delay (most are about the app itself), so H1 had too few cases to find a difference. Peak-season ratings are lower (H2), which fits a fleet under strain but has other possible causes. FlyArystan, whose A320neos were left without engines first, gets more disruption complaints than Air Astana (H3). **Next:** repeat the H1 test on flight-level data (cancellations and delays per month, A320neo vs other types). **Meanwhile (Goldratt):** plan the summer schedule on the number of engines that will really be available, rest engines in winter, and secure spare engines before summer 2027.

## Public evidence (accessed 18 Dec 2026)
1. Asian Aviation (17 Mar 2026): 22 unscheduled engine removals in 2025; up to 13 aircraft grounded in peak season: https://asianaviation.com/posts/air-astana-reports-revenue-growth-despite-engine-problems
2. CAPA (2026): about 18 months off-wing per engine; repair-shop backlog expected through 2028: https://centreforaviation.com/news/air-astana-group-reports-two-unscheduled-engine-removals-in-1q2026-1358011
3. Aerospace Global News: 14 unplanned removals in summer 2025 cut Q3 earnings by $24m: https://aerospaceglobalnews.com/news/air-astana-pratt-whitney-gtf-earnings-loss/
4. ch-aviation (2026): groundings down about 60% year-on-year; target of zero groundings in 2027: https://www.ch-aviation.com/news/170442-air-astana-targets-zero-gtf-groundings-in-2027
5. Kursiv (12 Nov 2026): 9M 2026 net loss $2.7m vs $31.2m profit in 9M 2025: https://kz.kursiv.media/en/2026-11-12/engk-nknk-air-astana-posts-2-7-million-loss-despite-revenue-growth/
6. Trend.az (12 Nov 2026): share of fuel bought in Kazakhstan rose to 75% (used to rule out fuel as the bottleneck): https://www.trend.az/casia/kazakhstan/4245623.html
7. Aviation Week: the group 'rests' GTF engines in winter to keep aircraft flying in the peak season: https://aviationweek.com/air-transport/kazakhstan-flag-carrier-air-astana-continues-engine-saving-policies
8. KASE: Air Astana results for Q3 and 9M 2026 (official filing): https://kase.kz/en/news/show/1580231/

## Data sources
- Google Play: Air Astana app: https://play.google.com/store/apps/details?id=kz.MobyDev.AirAstana (downloaded 2026-12-18)
- Google Play: FlyArystan app: https://play.google.com/store/apps/details?id=kz.flyarystan (downloaded 2026-12-18)
- App Store: Air Astana app (public reviews RSS): https://apps.apple.com/kz/app/air-astana/id595946112 (downloaded 2026-12-18)
- App Store: FlyArystan app (public reviews RSS): https://apps.apple.com/kz/app/id1495170134 (downloaded 2026-12-18)

## How to reproduce
Open `analysis.ipynb` in Google Colab and run all cells. If `data_raw.csv` is in the folder, the notebook uses it and gives the same
`data_clean.csv` and results; without it, it downloads fresh reviews.
