# Dataset: OPUS-100 English–Urdu (Task C1)

- **Source:** Hugging Face Datasets (`Helsinki-NLP/opus-100`, config `en-ur`)
- **URL:** https://huggingface.co/datasets/Helsinki-NLP/opus-100
- **Pretrained Comparison Model:** https://huggingface.co/Helsinki-NLP/opus-mt-en-ur
- **Citation:** Biao Zhang, Philip Williams, Ivan Titov, and Rico Sennrich, "Improving Massively Multilingual Neural Machine Translation and Zero-Shot Translation," *ACL*, 2020; Tiedemann, "Parallel Data, Tools and Interfaces in OPUS," *LREC*, 2012.

## How to Download

Using Hugging Face `datasets`:

```python
from datasets import load_dataset

en_ur = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```

Note: Datasets and trained model checkpoints (> 50 MB) are excluded via `.gitignore` and not committed to GitHub.
