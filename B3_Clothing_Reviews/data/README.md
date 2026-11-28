# Dataset: Women's E-Commerce Clothing Reviews

## Source
- **Platform:** Kaggle  
- **Dataset:** nicapotato/womens-ecommerce-clothing-reviews  
- **URL:** https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews

## Download Instructions

### Option 1: Kaggle CLI
```bash
kaggle datasets download -d nicapotato/womens-ecommerce-clothing-reviews --unzip -p data/
```

### Option 2: Kaggle Website
1. Go to https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews
2. Download and extract to this `data/` directory

## Dataset Description
- **File:** `Womens Clothing E-Commerce Reviews.csv`
- **Samples:** 23,486 reviews  
- **Target:** `Rating` — 1 to 5 stars (heavily skewed toward 5)
- **Features (10):** Clothing ID, Age, Title, Review Text, Rating, Recommended IND, Positive Feedback Count, Division Name, Department Name, Class Name

> ⚠️ **Data Leakage Warning:** Do NOT use `Recommended IND` as an input feature. The customer fills in `Recommended IND` at the same moment as `Rating`, so it would not be available at prediction time and its inclusion constitutes data leakage.

> ⚠️ **Cleaning Required:** Drop rows where `Review Text` is empty (845 rows).

- **License:** CC0 Public Domain

## Citation
Nicapotato. Women's E-Commerce Clothing Reviews. Kaggle, 2018. https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews
