# Dataset: XSum (Extreme Summarisation)

## Source
- **Platform:** Hugging Face Datasets  
- **Dataset:** EdinburghNLP/xsum  
- **URL:** https://huggingface.co/datasets/EdinburghNLP/xsum

## Download Instructions

```python
from datasets import load_dataset  # pip install datasets

xsum = load_dataset("EdinburghNLP/xsum")
# Official splits: train (204,045), validation (11,332), test (11,334)

# Sample the required subsets with fixed seed
import random
SEED = 42

train_subset = xsum['train'].shuffle(seed=SEED).select(range(20000))
val_subset = xsum['validation'].shuffle(seed=SEED).select(range(1000))
test_subset = xsum['test'].shuffle(seed=SEED).select(range(1000))
```

## Dataset Description
- **Task:** Abstractive summarisation of BBC news articles into one-sentence summaries  
- **Full size:** 226,711 BBC articles + summaries  
- **Use:** 20,000 train / 1,000 validation / 1,000 test  
- **Features:** `document` (article), `summary` (one-sentence journalist summary), `id`  
- **Key property:** XSum summaries are **genuinely abstractive** — 83%+ of summary bigrams don't appear in the article, making extractive approaches (like Lead-1) much less effective than on other news datasets.
- **License:** MIT License

## Pretrained Model

```python
from transformers import T5ForConditionalGeneration, T5Tokenizer

model = T5ForConditionalGeneration.from_pretrained("t5-small")
tokenizer = T5Tokenizer.from_pretrained("t5-small")
```

## Citation
Narayan, S., Cohen, S.B., Lapata, M. *Don't Give Me the Details, Just the Summary! Topic-Aware Convolutional Neural Networks for Extreme Summarization.* EMNLP 2018. https://huggingface.co/datasets/EdinburghNLP/xsum
