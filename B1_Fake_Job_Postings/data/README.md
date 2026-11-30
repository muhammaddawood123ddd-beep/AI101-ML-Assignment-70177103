# Dataset: Real or Fake Job Postings — EMSCAD (Task B1)

- **Source:** Kaggle (`shivamb/real-or-fake-fake-jobposting-prediction`)
- **URL:** https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction
- **Original Dataset:** Employment Scam Aegean Dataset (EMSCAD), University of the Aegean
- **Citation:** S. Vidros, C. Kolias, G. Kambourakis, and L. Akoglu, "Automatic Detection of Online Recruitment Frauds: Characteristics, Methods, and a Public Dataset," *Future Internet*, vol. 9, no. 1, p. 6, 2017.

## How to Download

Using `kagglehub`:

```python
import kagglehub
path = kagglehub.dataset_download("shivamb/real-or-fake-fake-jobposting-prediction")
```

Or via Kaggle CLI (`kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip -p data/`). The CSV (`fake_job_postings.csv`) is excluded from git via `.gitignore`.
