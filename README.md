# Linear Algebra Fall 2026 - Semester Project

Linear Regression & the Rayleigh Quotient

Group: 25I-3014, 25I-3039

## Files
- `part_A.ipynb` - Part A: linear regression from scratch (Auto MPG)
- `part_B.ipynb` - Part B: Rayleigh quotient, PCA, LDA, spectral partitioning (Wine)
- `report.pdf` - project report
- `requirements.txt` - required libraries

## How to run
1. Install Python 3.10+ and the libraries:
   ```
   pip install -r requirements.txt
   ```
2. Open each notebook in Jupyter and choose **Run All**:
   ```
   jupyter notebook part_A.ipynb
   jupyter notebook part_B.ipynb
   ```

## Notes
- Part A loads the dataset with `seaborn.load_dataset("mpg")`, which needs an internet connection the first time. If offline, download `mpg.csv` and place it next to `part_A.ipynb`.
- Part B uses `sklearn.datasets.load_wine()`, so no download is needed.
- Random seed is 42 in both notebooks.
