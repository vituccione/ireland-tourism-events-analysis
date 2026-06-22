# Data

Four datasets support this analysis. Levels of measurement (nominal, ordinal, interval, ratio)
are noted because they determine which statistical methods are appropriate.

## Files & sources

| File | Rows | Source |
|------|-----:|--------|
| `events.csv` | ~20,400 | Tourism events listing (name, type, venue, county, coordinates, price, dates). |
| `population.csv` | ~2,100 | **CSO Ireland** — census population by county and sex. |
| `tourism.csv` | ~500 | **CSO Ireland** — tourism statistics by main reason for travel. |
| `venues.csv` | ~210 | Venue ratings and types, collected via the **Google Places API**. |

> CSO data is published as open data by the Central Statistics Office (Ireland).
> Venue attributes were derived from the Google Places API; redistribution here is limited to
> aggregate rating/type fields for academic reproducibility. The API key used for collection has
> been removed from the notebook.

## Data dictionary (events)

| Column | Type | Level | Description |
|--------|------|-------|-------------|
| `name` | object | Nominal | Name of the event. |
| `event_type` | object | Nominal | Type of event (e.g., Event, Festival). |
| `desc` | object | Nominal | Description of the event. |
| `booking_URL` | object | Nominal | URL for booking tickets. |
| `venue` | object | Nominal | Venue where the event takes place. |
| `address` | object | Nominal | Full address of the venue. |
| `county` | object | Nominal | County hosting the event. |
| `latitude` | float64 | Interval | Latitude of the venue. |
| `longitude` | float64 | Interval | Longitude of the venue. |
| `is_free` | int64 | Nominal | Whether the event is free (0 = no, 1 = yes). |
| `price` | float64 | Ratio | Event price (if not free). |

Engineered features added during the analysis include event **duration**, **month**,
**is_weekend**, **season**, **booking platform**, **distance from Dublin**, **population**,
**foreign visitors**, and **venue rating/type**.
