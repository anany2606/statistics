# Statistics Practice

A collection of hands-on Jupyter notebooks covering core statistics concepts, sampling methods, probability distributions, and hypothesis testing using Python.

## Repository Structure

```text
statistics/
├── central_tendency.ipynb                 # Mean, median, and mode examples
├── hypothesis.ipynb                       # One-sample t-test example
├── test_hypothesis.ipynb                  # Z-test, t-test, ANOVA, and Chi-square tests
├── histogram_kde_template.ipynb           # Reusable histogram + KDE visualization template
├── bar_chart/
│   ├── bar.ipynb                          # Histogram and KDE with synthetic normal data
│   ├── 1_bell_male_height.ipynb           # Bell-shaped distribution (male height)
│   ├── 2_right_skewed_insurance.ipynb     # Right-skewed distribution (insurance charges)
│   ├── 3_left_skewed_life_expectancy.ipynb # Left-skewed distribution (life expectancy)
│   ├── 4_bimodal_weight_height.ipynb      # Bimodal distribution (weight)
│   ├── 5_outliers_titanic.ipynb           # Distribution with outliers (Titanic fare)
│   └── *.csv                              # Datasets used by the distribution notebooks
├── sampling_techniques/
│   └── sampling.ipynb                     # Simple random, systematic, stratified, and cluster sampling
├── requirements.txt                       # Python dependencies
└── .gitignore
```

## Topics Covered

- **Descriptive Statistics** (`central_tendency.ipynb`): Mean, median, and mode with NumPy.
- **Sampling Techniques** (`sampling_techniques/sampling.ipynb`): Simple random, systematic, stratified, and cluster sampling.
- **Distributions & KDE** (`bar_chart/`): Histograms and Kernel Density Estimation (KDE) across normal, right-skewed, left-skewed, bimodal, and outlier-heavy real-world datasets, plus a reusable template (`histogram_kde_template.ipynb`).
- **Hypothesis Testing** (`hypothesis.ipynb`, `test_hypothesis.ipynb`): One-sample Z-test, one-sample t-test, one-way ANOVA, and Chi-square test of independence.

## Setup & Usage

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd statistics
   ```
2. Create and activate a virtual environment (optional, recommended):
   ```bash
   python -m venv .venv
   # Windows (PowerShell)
   .venv\Scripts\Activate.ps1
   # macOS / Linux
   source .venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
