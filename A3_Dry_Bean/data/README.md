# Dataset: Dry Bean Dataset

## Source
- **Repository:** UCI Machine Learning Repository  
- **Dataset ID:** 602  
- **URL:** https://archive.ics.uci.edu/dataset/602/dry+bean+dataset

## Download Instructions

```python
from ucimlrepo import fetch_ucirepo  # pip install ucimlrepo
dry_bean = fetch_ucirepo(id=602)
X = dry_bean.data.features   # 16 shape features
y = dry_bean.data.targets    # Class (7 bean varieties)
```

## Dataset Description
- **Samples:** 13,611  
- **Features:** 16 numeric shape features (Area, Perimeter, MajorAxisLength, MinorAxisLength, AspectRation, Eccentricity, ConvexArea, EquivDiameter, Extent, Solidity, roundness, Compactness, ShapeFactor1-4)  
- **Classes (7):** Barbunya, Bombay, Cali, Dermason (3546), Horoz, Seker, Sira — imbalanced  
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

## Citation
M. Koklu, I. A. Ozkan. *Multiclass Classification of Dry Beans Using Computer Vision and Machine Learning Techniques.* Computers and Electronics in Agriculture, 174, 105507, 2020.
