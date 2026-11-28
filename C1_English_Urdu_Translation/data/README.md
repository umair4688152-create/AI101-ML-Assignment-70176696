# Dataset: OPUS-100 English-Urdu (en-ur)

## Source
- **Platform:** Hugging Face Datasets  
- **Dataset:** Helsinki-NLP/opus-100  
- **Config:** en-ur  
- **URL:** https://huggingface.co/datasets/Helsinki-NLP/opus-100

## Download Instructions

```python
from datasets import load_dataset  # pip install datasets

# Load English-Urdu split
en_ur = load_dataset("Helsinki-NLP/opus-100", "en-ur")
# Splits: train (~1M), validation (2000), test (2000)

# Use a cleaned 50k-100k training subset:
import random
random.seed(42)
train_data = en_ur['train'].shuffle(seed=42).select(range(100000))
val_data = en_ur['validation']
test_data = en_ur['test']
```

## Pretrained Model

```python
from transformers import MarianMTModel, MarianTokenizer

model_name = "Helsinki-NLP/opus-mt-en-ur"
tokenizer = MarianTokenizer.from_pretrained(model_name)
model = MarianMTModel.from_pretrained(model_name)
```

## Dataset Description
- **Task:** English → Urdu machine translation  
- **Train:** ~1,000,000 sentence pairs (use 50k-100k cleaned subset)  
- **Validation:** 2,000 pairs  
- **Test:** 2,000 pairs  
- **Source:** OPUS (Open Parallel Corpus) — subtitles, software localization, web sources  
- **License:** CC0 (data from various sources)

> ⚠️ **Cleaning Required:** Remove pairs with empty text, length ratio >3, >30 tokens, or Urdu text with no Urdu script (Unicode range: 0x0600-0x06FF).

## Citation
Schwartz, L., et al. *The OPUS-100 corpus.* 2020. https://huggingface.co/datasets/Helsinki-NLP/opus-100
