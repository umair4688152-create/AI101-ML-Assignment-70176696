# Dataset: Concrete Compressive Strength

## Source
- **Repository:** UCI Machine Learning Repository  
- **Dataset ID:** 165  
- **URL:** https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength

## Download Instructions

```python
from ucimlrepo import fetch_ucirepo  # pip install ucimlrepo
concrete = fetch_ucirepo(id=165)
X = concrete.data.features   # 8 input features
y = concrete.data.targets    # CompressiveStrength in MPa
```

## Dataset Description
- **Samples:** 1,030  
- **Features:** 8 numeric inputs (all in kg/m³, except Age in days)
  - Cement, BlastFurnaceSlag, FlyAsh, Water, Superplasticizer, CoarseAggregate, FineAggregate, Age
- **Target:** Compressive Strength (MPa), range 2.33–82.60
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

## Citation
I-C. Yeh. *Modeling of strength of high-performance concrete using artificial neural networks.* Cement and Concrete Research, Vol. 28, No. 12, pp. 1797–1808, 1998.
