# AI-101 Machine Learning Assignment — Three Data Modalities

| Field | Details |
|---|---|
| **Student Name** | Muhammad Dawood |
| **Roll Number** | `70177103` |
| **Section** | C |
| **Course** | Introduction to Artificial Intelligence (`AI-101`) — Fall 2026 |
| **Instructor** | Dr. Muhammad Awais |
| **Graded Tasks (1 per Pool)** | `A2` (Pool A — Numerical), `B1` (Pool B — Mixed), `C1` (Pool C — Seq2Seq) |
| **Bonus Tasks Attempted** | None (3 graded tasks) |
| **Repository** | https://github.com/muhammaddawood123ddd-beep/AI101-ML-Assignment-70177103 |

---

## Deliverables & Links

| Pool | Task ID | Title | Notebook (Executed) | Report PDF (2-Page IEEE) | Dataset Instructions |
|---|---|---|---|---|---|
| Pool A (Numerical) | **A2** | Predicting Concrete Compressive Strength | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177103_A2_Report.pdf](A2_Concrete_Strength/report/70177103_A2_Report.pdf) | [data/README.md](A2_Concrete_Strength/data/README.md) |
| Pool B (Mixed) | **B1** | Detecting Fraudulent Job Postings | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70177103_B1_Report.pdf](B1_Fake_Job_Postings/report/70177103_B1_Report.pdf) | [data/README.md](B1_Fake_Job_Postings/data/README.md) |
| Pool C (Seq2Seq) | **C1** | English-to-Urdu Neural Machine Translation | [C1_notebook.ipynb](C1_English_Urdu_NMT/C1_notebook.ipynb) | [70177103_C1_Report.pdf](C1_English_Urdu_NMT/report/70177103_C1_Report.pdf) | [data/README.md](C1_English_Urdu_NMT/data/README.md) |

Additional required files:
- [AI_DISCLOSURE.md](AI_DISCLOSURE.md)
- [requirements.txt](requirements.txt)
- [.gitignore](.gitignore)

---

## Repository Structure

```text
AI101-ML-Assignment-70177103/
|-- README.md
|-- AI_DISCLOSURE.md
|-- requirements.txt
|-- .gitignore
|-- A2_Concrete_Strength/
|   |-- A2_notebook.ipynb
|   |-- data/README.md
|   |-- figures/
|   `-- report/
|       |-- 70177103_A2_Report.pdf
|       `-- source/70177103_A2_Report.tex
|-- B1_Fake_Job_Postings/
|   |-- B1_notebook.ipynb
|   |-- data/README.md
|   |-- figures/
|   `-- report/
|       |-- 70177103_B1_Report.pdf
|       `-- source/70177103_B1_Report.tex
`-- C1_English_Urdu_NMT/
    |-- C1_notebook.ipynb
    |-- data/README.md
    |-- figures/
    `-- report/
        |-- 70177103_C1_Report.pdf
        `-- source/70177103_C1_Report.tex
```

---

## How to Run the Code

1. **Create a Python 3.11 environment and install dependencies:**

   ```bash
   python -m venv venv
   # Windows: venv\Scripts\activate
   # Linux/macOS: source venv/bin/activate
   pip install -r requirements.txt
   ```

2. **Download datasets (excluded from Git via `.gitignore`):**
   - **A2:** Automatically downloaded via `ucimlrepo` (`id=165`) when running the notebook (see `A2_Concrete_Strength/data/README.md`).
   - **B1:** Downloaded via `kagglehub` (`shivamb/real-or-fake-fake-jobposting-prediction`) or Kaggle CLI into `B1_Fake_Job_Postings/data/fake_job_postings.csv` (see `B1_Fake_Job_Postings/data/README.md`).
   - **C1:** Automatically downloaded via Hugging Face `datasets` (`Helsinki-NLP/opus-100`, `en-ur`) and `transformers` (`Helsinki-NLP/opus-mt-en-ur`) (see `C1_English_Urdu_NMT/data/README.md`).

3. **Execute any notebook top-to-bottom:**

   ```bash
   cd A2_Concrete_Strength && jupyter nbconvert --to notebook --execute --inplace A2_notebook.ipynb
   cd ../B1_Fake_Job_Postings && jupyter nbconvert --to notebook --execute --inplace B1_notebook.ipynb
   cd ../C1_English_Urdu_NMT && jupyter nbconvert --to notebook --execute --inplace C1_notebook.ipynb
   ```

All experiments fix `RANDOM_SEED = 42` for reproducibility and keep all preprocessing, scaling, vectorization, and vocabulary construction strictly inside the training split.
