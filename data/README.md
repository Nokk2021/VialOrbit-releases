# VialOrbit UK food catalogue
The independently redistributable database in `uk-food-catalogue.json.gz` is a UK-market subset of the public Lethio off-derived-build19 export (36,940 products). Source data from [Open Food Facts](https://world.openfoodfacts.org), downloaded 2026-08-17 and processed by the Lethio project 2026-10-08. Source: https://github.com/TerjeRu/lethio-food-db/releases/tag/off-derived-build19

Contains information from Open Food Facts (https://world.openfoodfacts.org), made available under the **Open Database License (ODbL) 1.0**. © Open Food Facts contributors. See [ODbL LICENSE](ODbL-LICENSE.txt) and [Database Contents License (DbCL) 1.0](https://opendatacommons.org/licenses/dbcl/1-0/). The ODbL applies to this data catalogue; no personal food diary records, source app code, or non-OFF starter products are included.

## Transform and format
Filtered to UK-market records (`country=UK` or `GB`) with a gram-based label and valid barcode. Validated GTIN check digits, removed duplicate codes, missing/invalid main nutrition fields, and rows with implausible sums of macronutrients (8 rows). Product text cleaned; nutrition values rounded to three decimals. Missing optional values are JSON null, not zero. Each row has `barcode, name, brand, kcal, protein, carbs, fat, sugar, fibre` (nutrition per 100 g). This is a snapshot, not a comprehensive or live retailer inventory.

The gzip can be opened using standard decompression software. The included licence permits use and redistribution subject to attribution and share-alike.
