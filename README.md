# Used Car Listings: Data Cleaning and Feature Engineering

Source data: VirtualWorks practice dataset (synthetic), `used_car_listings.csv` (4,269 rows). Licence: free to use for this internship.

## Files
- `Car_Data_Cleaning.ipynb`: full notebook, including the `clean_used_car_listings` function
- `clean_used_car_listings.csv`: cleaned data with new features
- `model_ready_used_car_listings.csv`: one-hot encoded and scaled data
- `cleaning_log.csv`: the cleaning log below

## Cleaning log

| Step | Rows before | Rows after | Why |
|---|---|---|---|
| 0. Drop duplicate rows | 4269 | 4244 | Exact repeats add no information |
| 1. Standardise labels | 4244 | 4244 | Fixed case, spaces, M/A, New Delhi |
| 2. Drop price <= 0 | 4244 | 4242 | Price cannot be zero or negative |
| 3. Drop km_driven == 0 | 4242 | 4241 | Used car with 0 km is unrealistic |
| 4. Drop extreme price outliers | 4241 | 4235 | Above Q3 + 3*IQR, likely typos |
| 5. Fill owners with "Unknown" | 4235 | 4235 | Keep rows, mark unknown |
| 6. Fill engine_cc / mileage with group median | 4235 | 4235 | Median is robust to outliers |
| 7. Create features | 4235 | 4235 | car_age, km_per_year, price_per_1000km, age_group, city_len |
| 8. Encode and scale | 4235 | 4235 | Ordinal owners, one-hot categories, standard-scaled numbers |

## Notes
- Electric cars have blank `engine_cc` and `mileage_kmpl` by design (per the data dictionary), so those 43 mileage blanks are not errors.
- Reference year for `car_age` is 2024 (my assumption).
- Scaler is fitted on the full data; if the data is split for modelling, fit it on the training part only.
