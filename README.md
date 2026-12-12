# P9 — Combined Arabic Sentiment Improvements

ITML601 Capstone — Classical Neural Arabic NLP  
College of Information Technology, University of Bahrain, Manama, Bahrain

**Students**

- Sughra Hassan — 20165579@stu.uob.edu.bh
- Fatema AlSaadoon — 20030345@stu.uob.edu.bh
- Qabas Elayan — 20174119@stu.uob.edu.bh

## Project overview

This project reproduces and extends the Arabic product-review sentiment classifier from [ARBML](https://github.com/ARBML/ARBML). The original task is binary sentiment classification: label `0` is negative and label `1` is positive.

The complete experiment is contained in **`P9.ipynb`**. It includes dataset loading, preprocessing, tokenization, model construction, training, evaluation, statistical comparison, figures, and seed-42 error-analysis outputs. No separate experiment `.py` scripts are required.

The notebook compares:

- **Baseline BiGRU:** original cleaning, no OOV token, embedding dimension 32, 32 GRU units per direction, 32 dense units, dropout 0.3, and seven epochs.
- **Combined system:** Arabic normalization, an explicit `<OOV>` token, Early Stopping, embedding dimension 64, 64 GRU units per direction, 64 dense units, and dropout 0.4.

Both systems use identical training, validation, and test record IDs for each seed. The test set never controls Early Stopping.

## Repository structure

This README follows the current GitHub repository layout:

```text
P9/
├── .github/
├── .venv/                                  # local environment; do not commit
├── datasets/                               # required to rerun the notebook
│   └── Product Reviews/
│       └── product_review.txt
├── editable/
│   ├── P9_Combined_IEEE_Report (1).docx
│   └── P9 Arabic Sentiment — Combined Improvements Defense.pptd
├── p9_sentiment/
│   └── results_combined/
│       ├── runs/                           # per-run JSON evidence
│       ├── combined_accuracy.png
│       ├── combined_confusion_matrices.png
│       ├── paired_runs_combined.csv
│       ├── seed42_combined_predictions.csv
│       └── summary_combined.json
├── .gitignore
├── P9.ipynb
├── requirements.txt
└── README.md
```

The `.github/` directory contains repository metadata. The `editable/` directory contains the report and presentation source documents. Experimental evidence is stored under `p9_sentiment/results_combined/`.

## Dataset

The notebook expects the bundled ARBML product-review dataset at:

```text
datasets/Product Reviews/product_review.txt
```

The dataset contains **1,648 usable reviews: 815 negative and 833 positive**.

The current notebook uses this project location:

```python
root = Path(r'C:/projects/P9')
```

If you clone or move the repository, update this line in the dataset-loading cell to your local repository path. For example:

```python
root = Path(r'D:/your-location/P9')
```

Do not change the dataset’s internal folder name `Product Reviews` or filename `product_review.txt`.

## Environment

The recorded execution environment is:

| Component | Version/details |
| --- | --- |
| Operating system | Windows 10 |
| Python | 3.11.3 |
| TensorFlow | 2.18.1 |
| NumPy | 2.0.2 |
| scikit-learn | 1.7.2 |
| SciPy | 1.13.1 |
| Device | CPU |

Python 3.11 is recommended for the closest match. A GPU is not required. Matplotlib and Jupyter are also installed through `requirements.txt`; their exact versions were not recorded in the executed output.

## Installation

Open PowerShell inside the `P9` repository folder and run:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If `py -3.11` is unavailable, use your existing compatible Python 3.11 installation or install Python 3.11 first.

### Recommended `.gitignore`

Keep the virtual environment and local caches out of GitHub:

```gitignore
.venv/
__pycache__/
.ipynb_checkpoints/
*.pyc
.DS_Store
Thumbs.db
```

The dataset and result evidence can remain tracked when they are required for the course submission.

## Run the notebook in VS Code

1. Open the **`P9`** folder in VS Code.
2. Open **`P9.ipynb`**.
3. Click **Select Kernel**.
4. Choose the Python environment associated with:

   ```text
   .venv\Scripts\python.exe
   ```

5. In the configuration cell, keep:

   ```python
   RUN_TRAINING = True
   ```

6. Run the cells from top to bottom, or select **Run All**.
7. The first complete run trains **ten models**: one baseline and one combined model for each seed in `42, 43, 44, 45, 46`.
8. Wait until all ten runs and the result, figure, and error-analysis cells have completed.
9. Save the notebook with its outputs.

TensorFlow deprecation or retracing warnings are not necessarily failed runs. A failed cell displays a Python traceback and must be corrected before continuing.

## Reload saved results

After a successful complete training run, you can set:

```python
RUN_TRAINING = False
```

The notebook then reloads the saved paired results instead of retraining all ten models. Do not use this setting in a fresh repository before the result files have been generated.

## Results and output files

A full run writes results to:

```text
p9_sentiment/results_combined/
```

| File | Contents |
| --- | --- |
| `paired_runs_combined.csv` | All ten runs, per-seed metrics, confusion counts, and training times |
| `summary_combined.json` | Aggregate accuracy, macro-F1, OOV, statistical tests, and environment |
| `seed42_combined_predictions.csv` | All 165 seed-42 test records, both systems’ predictions, probabilities, and error flags |
| `combined_accuracy.png` | Five paired accuracy comparisons and the paired means |
| `combined_confusion_matrices.png` | Aggregate baseline and combined confusion matrices |
| `runs/*.json` | Per-run histories, predictions, split IDs, and related run evidence |

The prediction CSV includes an `error_category` field for manual review. Categories should be assigned only after reading the full Arabic review. Apparent text–label disagreement is not proof of an annotation error.

## Experimental design

For each seed:

- 1,483 records form the train–validation partition and 165 form the test partition.
- The train–validation partition is divided into 1,334 training and 149 validation records.
- Splits are shuffled and stratified.
- Tokenizers are fitted on training reviews only.
- Both systems receive identical record IDs and initialization seeds.
- Early Stopping monitors validation loss with patience two and restores the best weights.
- The test set is used only for final evaluation.
- Maximum sequence length is 113 and batch size is 128.

Several treatments are evaluated together. Therefore, this experiment measures the effect of the **complete combined package**, not the independent effect of normalization, OOV handling, Early Stopping, or increased model capacity. A follow-up ablation study is required to separate those effects.

## Main results

### Per-seed held-out accuracy

| Seed | Baseline | Combined | Delta |
| ---: | ---: | ---: | ---: |
| 42 | 82.42% | 84.24% | +1.82 pp |
| 43 | 80.61% | 78.79% | −1.82 pp |
| 44 | 84.85% | 82.42% | −2.42 pp |
| 45 | 76.97% | 84.24% | +7.27 pp |
| 46 | 84.85% | 84.24% | −0.61 pp |

### Aggregate findings

| Measure | Baseline | Combined | Change |
| --- | ---: | ---: | ---: |
| Mean test accuracy | 81.9394% | 82.7879% | +0.8485 pp |
| Mean macro-F1 | 81.8664% | 82.7702% | +0.9038 points |
| Mean test OOV rate | 25.6952% | 24.1831% | −1.5121 points |
| Mean vocabulary size | 5,828 | 5,601 | −227 token types |

Additional observations:

- Accuracy improves on two seeds and declines on three.
- Baseline accuracy sample SD: **3.3029 pp**.
- Combined accuracy sample SD: **2.3706 pp**.
- Paired-delta sample SD: **3.9417 pp**.
- Cohen’s paired `dz`: approximately **0.2153**.
- Paired 95% interval for mean accuracy change: **−4.0458 to +5.7428 pp**.
- Wilcoxon signed-rank `p = 1.0`; exact sign-test `p = 1.0`.
- Combined observed epochs: **7, 9, 7, 7, 6**.
- Seed-42 errors decrease from **29 baseline errors to 26 combined errors**.
- Baseline aggregate confusion counts: TN=343, FP=67, FN=82, TP=333.
- Combined aggregate confusion counts: TN=333, FP=77, FN=65, TP=350.
- False negatives decrease by 17, while false positives increase by 10.

## Interpretation

> The combined system increased average accuracy by approximately 0.85 percentage points and reduced OOV and seed-42 errors, but the accuracy gain was inconsistent and not statistically reliable.

Do not report only seed 45 or the highest individual result. Seed 45 strongly influences the mean. The 825 aggregate test evaluations are descriptive rather than independent statistical replicates because reviews can appear in multiple test splits.

The original notebook’s single-run validation results, including 88.48%, use a different evaluation protocol and are not directly comparable with these controlled five-seed test averages.

A lower OOV rate and smaller vocabulary demonstrate representation-level changes. They do not independently prove better predictions.

## Report and presentation

The editable source documents are stored in `editable/`:

- **`P9_Combined_IEEE_Report (1).docx`** — six-page IEEE report.
- **`P9 Arabic Sentiment — Combined Improvements Defense.pptd`** — editable eight-slide defense presentation.

Open the PPTD in its compatible presentation editor to review it and export PPTX. Before submission, complete the group’s actual individual-contribution record rather than inventing contributions.

## Ethical and methodological limitations

- The dataset is small and limited to product reviews; results may not transfer to other Arabic domains or dialects.
- Automatically assigned labels can disagree with a reader’s interpretation of a review.
- Five paired seeds provide limited statistical power, and the interval includes both negative and positive effects.
- Combining multiple modifications prevents treatment-level attribution.
- The twelve displayed error examples are qualitative cases, not a validated audit of all 26 combined-system errors.
- This classifier is intended for instruction and offline analysis, not automated decisions about customers or people.
- Practical reuse would require human review, consent-aware data, and fresh domain-specific evaluation.

## Acknowledgment

Base repository: [ARBML/ARBML](https://github.com/ARBML/ARBML)  
Original notebook: `Interfaces/Notebooks/Arabic_Sentiment_Classification.ipynb`  
Bundled dataset: `datasets/Product Reviews/product_review.txt`  
ARBML license: MIT
