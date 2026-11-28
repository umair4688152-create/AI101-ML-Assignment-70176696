# Dataset: Breast Cancer Wisconsin (Diagnostic)

## Source
- **Repository:** UCI Machine Learning Repository  
- **Dataset ID:** 17  
- **URL:** https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic  
- **Also available via:** `sklearn.datasets.load_breast_cancer()`

## Download Instructions

### Option 1: sklearn (Recommended — no download needed)
```python
from sklearn.datasets import load_breast_cancer
data = load_breast_cancer(as_frame=True)
X = data.data
y = data.target  # 0=malignant, 1=benign
```

### Option 2: UCI ML Repository
```python
from ucimlrepo import fetch_ucirepo
breast_cancer = fetch_ucirepo(id=17)
X = breast_cancer.data.features
y = breast_cancer.data.targets
```

## Dataset Description
- **Samples:** 569  
- **Features:** 30 real-valued features (mean, SE, and worst of 10 nucleus properties)  
- **Target:** Malignant (212) / Benign (357)  
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

## Citation
W.N. Street, W.H. Wolberg, O.L. Mangasarian. *Nuclear feature extraction for breast tumor diagnosis.* IS&T/SPIE 1993 International Symposium on Electronic Imaging: Science and Technology, volume 1905, pages 861-870, San Jose, CA, 1993.
