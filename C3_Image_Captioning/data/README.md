# Dataset: Flickr8k Image Captioning

## Source
- **Platform:** Kaggle  
- **Dataset:** adityajn105/flickr8k  
- **URL:** https://www.kaggle.com/datasets/adityajn105/flickr8k

## Download Instructions

### Option 1: Kaggle CLI
```bash
kaggle datasets download -d adityajn105/flickr8k --unzip -p data/
```

### Option 2: Kaggle Website
1. Go to https://www.kaggle.com/datasets/adityajn105/flickr8k
2. Download and extract to this `data/` directory

### Option 3: Google Colab (Kaggle Notebook recommended)
In Kaggle Notebook: Add Input → Search "flickr8k"

## Dataset Description
- **Images:** 8,091 real-world photographs  
- **Captions:** 5 human-written captions per image = 40,455 total captions  
- **Split strategy (CRITICAL):** Split by **image** (not caption), so all 5 captions of an image are in the same set:
  - Train: 6,000 images (30,000 captions)
  - Validation: 1,000 images (5,000 captions)
  - Test: 1,091 images (5,455 captions)
- **License:** University of Illinois Flickr-8k license (research use only)

## Expected File Structure After Download
```
data/
├── Images/
│   ├── 1000268201_693b08cb0e.jpg
│   ├── ...
│   └── (8091 .jpg files)
└── captions.txt   (image_id\tcaption format)
```

## Pretrained CNN Backbone

```python
import torchvision.models as models
# ResNet-50 (frozen, ImageNet pretrained)
encoder = models.resnet50(pretrained=True)
encoder.fc = torch.nn.Identity()  # remove classification head → 2048-d features
encoder.eval()
```

> ⚠️ **Important:** Cache the extracted CNN features (.npy files) to avoid re-extracting them on each run. These cache files are listed in .gitignore and should not be committed to GitHub.

## Citation
Hodosh, M., Young, P., Hockenmaier, J. *Framing Image Description as a Ranking Task: Data, Models and Evaluation Metrics.* JAIR, 47, 853-899, 2013.
