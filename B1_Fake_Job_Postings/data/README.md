# Dataset: Real or Fake Job Posting Prediction (EMSCAD)

## Source
- **Platform:** Kaggle  
- **Dataset:** shivamb/real-or-fake-fake-jobposting-prediction  
- **URL:** https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction

## Download Instructions

### Option 1: Kaggle CLI (requires Kaggle API token)
```bash
# Set up Kaggle API key: place kaggle.json in ~/.kaggle/
kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip -p data/
```

### Option 2: Kaggle Website
1. Go to https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction
2. Click "Download" button
3. Extract `fake_job_postings.csv` to this `data/` directory

### Option 3: Google Colab (attach as Kaggle dataset)
In Kaggle Notebook: Add Input → Search "real or fake job"

## Dataset Description
- **File:** `fake_job_postings.csv`
- **Samples:** 17,880 job postings  
- **Target:** `fraudulent` — 866 fraudulent (≈4.84%), 17,014 legitimate
- **Features (17):** title, location, department, salary_range, company_profile, description, requirements, benefits, telecommuting, has_company_logo, has_questions, employment_type, required_experience, required_education, industry, function, fraudulent
- **License:** Open Database License (ODbL)

## Citation
E. Amountidis et al. EMSCAD Dataset. University of the Aegean, 2014.
