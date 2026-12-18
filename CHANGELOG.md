# CHANGELOG

## 2.1.0

- `foods_db.json` now includes every nutrient in
  `Nutrient.originalNutrientTableEdit`: 148 ids, up from the 93 in
  `Nutrient.keepTheseNutrients`. Most of the new ids are individual fatty acids
  and sterols, and the most nutrients on one food goes from 81 to 122. Only
  `1062` (energy, kJ) is still dropped.
- `Nutrient.keepTheseNutrients` is commented out, kept for future use in
  usda_db_package.
- A nutrient id that is not in `Nutrient.originalNutrientTableEdit` is now
  skipped instead of throwing a `StateError`.

## 2.0.1

- `food_categories.json` is no longer written. The category table is now the
  static `FoodModel.foodCategories`, like the nutrient tables on `Nutrient`.
- `dart run` now writes only the 3 files the db package reads:
  `foods_db.json`, `autocomplete_hash.json` and `file_manifest.txt`.

## 2.0.0

- **BREAKING:** the keys inside each `foods_db.json` record are renamed to
  single characters: `description` is now `d` and `nutrients` is now `n`.
  Consumers of `foods_db.json` must read the new keys.
- Each food record has a new `c` key holding its USDA food category code as an
  int, for example `1800` for `Baked Products`.
- A new `food_categories.json` is written beside `foods_db.json`, mapping every
  category code to its name, for example `{"1800": "Baked Products", ...}`.
