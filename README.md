# India Airbnb: What Trending Stays Tell a New Host

An independent data analysis of 500 trending Airbnb listings across India: where they are, what they cost, and what separates top-rated hosts. Built with Excel, Tableau Public and Kepler.gl.

**Live dashboard:** [India Airbnb: Trending Stays (Tableau Public)](https://public.tableau.com/app/profile/manjusha.k2527/viz/IndiaAirbnbTrendingStays/IndiaAirbnbTrendingStays)

![Dashboard](images/dashboard.png)

![3D map of listings](images/kepler_3d_map.png)

> Independent project. Not affiliated with or endorsed by Airbnb.

---

## Business problem

Where in India are trending Airbnb stays concentrated, and what separates the higher-priced and better-rated listings, so that a new host knows where to list and how to price?

## Data

- **Source:** Kaggle, *India's Airbnb Gems 2024: Trending Picks* (`Airbnb_India_Top_500.csv`)
- **Size:** 500 listings, 9 original columns (address, coordinates, listing name, guests, price, room type, rating, Superhost flag)
- **Scope:** a curated list of *trending* listings, not the whole Indian Airbnb market

## Method

**1. Cleaning (Excel)**
- Renamed columns for compatibility with Tableau and Kepler.gl
- Checked for duplicates. None found; two listings share a name but are separate properties
- Fixed 3 encoding errors (scrambled "ç") and replaced 2 Hindi-script state names with English
- Cleaned the state field (abbreviations, spelling errors, missing states) using a lookup table, giving 22 standard states. States missing from the address were filled in using the listing's coordinates
- Standardised place names (for example Lonavla/Lonavala) and grouped them into 6 destination types: Beach & Coast, Hills & Mountains, Metro & City, Heritage & Culture, Backwaters, Countryside & Other. **Destination type was assigned manually from location and is a judgement call**
- Grouped 40 room types into 6 property groups
- Flagged price outliers with the IQR rule (High above ₹1,161) plus an Extreme tier above ₹5,000. Outliers were flagged, not deleted
- Kept the 304 missing ratings as "Not rated" instead of filling them in

**2. Analysis (Excel pivots and formulas)**
Medians instead of averages for price, because a few extreme listings pull the average up (₹938 average vs ₹508.5 median). Share-of-group instead of raw counts when comparing destination types.

**3. Visualisation**
- Tableau Public dashboard with State and Place filters
- Kepler.gl 3D map

## Key findings

1. **Supply is concentrated.** Goa (171) and Maharashtra (102) hold 273 of the 500 listings (55%).
2. **Location barely changes the typical price.** Median listed price is between ₹481 and ₹545 for every destination type.
3. **City listings are most often priced above the norm.** About 26% of Metro & City listings are above the outlier limit, compared with 13% overall.
4. **Among rated listings, Superhosts score higher** (4.83 vs 4.58) without charging more (median ₹481 vs ₹521.5).
5. **Price does not predict rating.** Across the 192 rated listings with non-extreme prices, price explains almost none of the variation in rating (R² close to 0).

**Takeaway for a new host:** location alone does not seem to justify a higher price here. Quality signals such as Superhost status look like the more dependable lever.

## Limitations

- 500 trending listings are not the whole market, so these findings do not describe all Airbnb stays in India
- 304 listings (61%) have no rating, so rating findings cover only 196 listings
- The price column is a "listed rate" with many repeated values, and it does not rise with the number of guests. The unit (per night or per person) is not confirmed, so treat prices with care
- Groups such as Backwaters (16 listings) and Shared room (2 listings) are too small for firm conclusions
- Destination type was assigned manually
- The dataset has no booking, views or availability data, so demand cannot be measured

## Repository contents

| File | Description |
|---|---|
| `data/airbnb_india_RAW.csv` | Original Kaggle file, untouched |
| `data/airbnb_india_clean.csv` | Cleaned dataset used in the dashboard |
| `data/state_map.csv`, `place_map.csv`, `room_map.csv` | Lookup tables used for cleaning |
| `notes/cleaning_notes.md` | Log of every cleaning decision |
| `tableau/India_Airbnb.twbx` | Packaged Tableau workbook |
| `images/` | Dashboard screenshot and 3D map |

## Tools

Excel (cleaning, pivots, lookups) · Tableau Public (dashboard) · Kepler.gl (3D map)

## What I learned

- Checking data quality before analysis, including encoding errors and an unclear price column
- Grouping messy categories with lookup tables and documenting the choices
- Using medians and shares so outliers and group size do not mislead
- Writing chart titles as findings and stating limits clearly

## Author

**Manjusha K**
[LinkedIn](https://linkedin.com/in/mxnjushaa/) · [GitHub](https://github.com/Mxnjusha) · [Portfolio](https://manjusha-portfolio.vercel.app)

Data source: Kaggle, *India's Airbnb Gems 2024: Trending Picks*. Check the dataset's licence on Kaggle before reusing it.
