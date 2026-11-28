# Dataset: Wine Reviews (WineEnthusiast)

## Source
- **Platform:** Kaggle  
- **Dataset:** zynicide/wine-reviews  
- **URL:** https://www.kaggle.com/datasets/zynicide/wine-reviews

## Download Instructions

### Option 1: Kaggle CLI
```bash
kaggle datasets download -d zynicide/wine-reviews --unzip -p data/
# Use file: winemag-data-130k-v2.csv
```

### Option 2: Kaggle Website
1. Go to https://www.kaggle.com/datasets/zynicide/wine-reviews
2. Download `winemag-data-130k-v2.csv`
3. Place in this `data/` directory

## Dataset Description
- **File:** `winemag-data-130k-v2.csv`
- **Samples:** ≈130,000 wine reviews (≈86k after de-duplication — MUST deduplicate before split)
- **Target:** `points` — critic score from 80 to 100
- **Features (13):** country, description (tasting note), designation, points, price, province, region_1, region_2, taster_name, taster_twitter_handle, title, variety, winery
- **License:** CC0 Public Domain

> ⚠️ **Important:** Remove exact duplicate rows (by description) BEFORE splitting the dataset. The raw file contains thousands of duplicates that would cause test-set leakage.

## Citation
Z. Thoutt. Wine Reviews. Kaggle, 2017. https://www.kaggle.com/datasets/zynicide/wine-reviews
