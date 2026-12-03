# CODEBOOK — Macao Tourism Growth & Community Spending

This codebook explains the research design, the tables and their joins, the units and encodings, and the caveats that must be kept when interpreting the results. For a per-column label, unit and definition, see `data_dictionary.csv`; for row counts, grain and hashes see `dataset_inventory.csv`; for official URLs see `sources.csv`.

---

## 1. Research questions

| Module | Question | Tables used |
|---|---|---|
| 1. Visitors & accommodation | Is growth driven by overnight or same-day arrivals? Does hotel demand move in sync with arrivals? | `tourism_monthly.csv`, `tourism_quarterly.csv` |
| 2. Visitors & spending | Which visitor type contributes more non-gaming spending? How do shopping, accommodation and food & beverage shares change? | `visitor_expenditure_quarterly.csv`, `visitor_expenditure_by_type_quarterly.csv`, `visitor_expenditure_by_category_quarterly.csv`, `tourism_quarterly.csv` |
| 3. Visitors & communities | Which districts receive the most visits, which retain visitors longest, and is change balanced across communities? | `district_monthly.csv`, `district_lookup.csv` (source/province/hourly tables available for extension) |

## 2. Analytical approach

- **Volume vs mix decomposition.** Visitor growth is split into a volume effect (more arrivals) and a structure effect (shift between overnight and same-day). Quarterly comparisons use published quarterly totals; monthly trends use calendar-month year-on-year comparisons to control seasonality.
- **Spending decomposition.** Spending changes are read as a volume term (more people), a structure term (mix of visitor types), and a within-type per-capita term. Per-capita category values are converted to shares; any residual between derived shares and published totals comes from rounding already applied at publication.
- **Two contrasting cases.** D01 (Areia Preta & Iao Hon) and D04 (Barca · San Kio) are purposely selected contrasting cases, not a random sample, not representative of all 24 districts, and not treatment vs control groups. Both have a complete 36-month series and published shop rents, so volume, stay and cost can be read on one timeline.

## 3. Core tables and key fields

### 3.1 `tourism_monthly.csv` — monthly Macao totals (36 rows, key: `period`)

| Field | Unit | Meaning |
|---|---|---|
| `period` | YYYY-MM | Monthly period key |
| `visitor_arrivals_count` | entries | Border-entry visitor arrivals; entries, not unique individuals |
| `same_day_visitors_count` | entries | Same-day visitor arrivals |
| `overnight_visitors_count` | entries | Overnight visitor arrivals; not equivalent to hotel guests |
| `hotel_guests_count` | guest arrivals | Guests of operating hotel establishments; includes Macao residents |
| `hotel_occupancy_pct` | percent 0–100 | Published monthly occupancy rate; not a revenue measure |
| `visitor_avg_stay_days` | days | Published rounded average visitor stay, all types |
| `hotel_guest_avg_stay_nights` | nights | Published rounded average hotel guest stay |
| `overnight_share` | fraction 0–1 | Overnight arrivals / total arrivals in the same period |

### 3.2 `tourism_quarterly.csv` — quarterly visitor counts (12 rows, key: `period`)

Quarterly counts are sums of the three published months (`months_included = 3`). No quarterly occupancy or stay average is fabricated; those measures remain monthly only. Joins to spending tables one-to-one on `period`, `year`, `quarter`.

### 3.3 Spending tables (quarterly, keys: `period`; `period` + `visitor_type`; `period` + `visitor_type` + `expense_category`)

| Table | Granularity | Key measures |
|---|---|---|
| `visitor_expenditure_quarterly.csv` | All visitors × quarter | `total_spending_mop` (MOP), `per_capita_spending_mop` (MOP per visit) |
| `visitor_expenditure_by_type_quarterly.csv` | Visitor type × quarter | `visitor_type` ∈ `total`, `overnight`, `same_day`; `total_spending_mop`, `per_capita_spending_mop` |
| `visitor_expenditure_by_category_quarterly.csv` | Type × category × quarter | `expense_category` ∈ `shopping`, `accommodation`, `food_beverages`, `transport`, `other`; `per_capita_spending_mop`, `category_share_pct_derived` |

- `category_share_pct_derived` is computed from already-rounded per-capita amounts; it is a derived share, not an officially published exact percentage.
- **Same-day accommodation was not published.** It is left absent in the same-day rows; it must not be filled with zero.

### 3.4 `district_monthly.csv` — district panel (864 rows, key: `period` + `district_id`)

| Field | Unit | Meaning |
|---|---|---|
| `district_id` | code | Project-local D01–D24 (not an official administrative code) |
| `district_name_zh / pt / en` | text | District names in Chinese, Portuguese, English |
| `visits` | visit events | Recorded events where a stay exceeds 30 minutes; repeats counted, not unique visitors |
| `average_stay_minutes` | minutes | Average dwell time per recorded visit event |

District visits are defined within the district and differ from DSEC border-entry arrivals; district visit events must not be summed and treated as an independent visitor total.

### 3.5 Extension tables

- `district_visits_by_source_monthly.csv` / `district_stay_by_source_monthly.csv` — split by published visitor source. The `overall` row is the aggregate and must not be added to sub-source rows; the listed Mainland, Hong Kong and Taiwan sources are not an exhaustive partition.
- `district_visits_by_mainland_province_monthly.csv` / `district_stay_by_mainland_province_monthly.csv` — major published Mainland provinces only, not all provinces. Some 2023 values are published N/A and remain empty (`value_status = published_n_a`); they must not be coerced to zero.
- `district_hourly_headcount_monthly.csv` — monthly average headcount by hour; an average that cannot be summed across hours to obtain a daily or monthly visitor count.
- `policy_context.csv`, `community_routes_context.csv` — background chronology and route descriptions only; they are not evidence of policy effects or observed passenger flows.

### 3.6 Provenance and quality tables

- `district_lookup.csv` — ID to multilingual name mapping and code basis.
- `sources.csv` — publisher, official URL, archived original file, SHA-256, retrieval timestamp.
- `dataset_inventory.csv` — grain, frequency, period range, row/column counts, encoding, hash per file.
- `quality_checks.csv` — extraction, format, range, primary-key and cross-table checks; `PASS` = passed, `NOTE` = kept publishing precision or scope caveat.

## 4. Join keys and conventions

- Monthly tables join on `period` (`YYYY-MM`); quarterly tables join on `period` (`YYYY-Qn`), with `year` and `quarter` as supporting keys.
- District tables join on `district_id`; names are resolved through `district_lookup.csv`.
- Encoding: all CSV files are **UTF-8 with BOM** and are read with `encoding="utf-8-sig"`.
- Missing values: keep the original missing marker; do not interpolate, forward-fill or zero-fill unpublished categories or provinces.

## 5. Measurement caveats (must carry into any report)

1. **Entries vs unique persons.** Arrivals and district visits count entries/events; repeats are possible. They are not unique visitor headcounts.
2. **Overnight ≠ hotel guest.** Overnight visitors are a border-entry classification; hotel guests include Macao residents. A hotel booking conversion rate cannot be constructed from these two series.
3. **Different stay units.** Visitor stay is in days, hotel guest stay in nights, district dwell in minutes; never average them together.
4. **Occupancy and shares are rates.** Occupancy is 0–100 percent; overnight share is 0–1 fraction. Do not sum occupancy rates or average shares across periods as if they were counts.
5. **Rounding residuals.** Spending totals are published to million MOP; independently rounded category parts may not sum exactly to the published total. Preserve published values and note the version and precision rather than correcting them silently.
6. **Scope of spending.** The consumption survey is a Macao-wide non-gaming estimate; it is not district-level merchant sales, profit or GDP.
7. **Descriptive limit.** The 36-month / 12-quarter window supports description and flagged associations only; it does not support multivariate forecasts, significance-test conclusions, or correlation-as-causation claims.
8. **Context dates.** Policy and route background recorded as of 2026-10-29 does not constitute evidence of 2023–2025 policy effects; the aggregated data support historical description and association, not causal policy identification.
