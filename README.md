# Statistics Practice

A collection of hands-on Jupyter notebooks organized by topic — from descriptive statistics and sampling methods to probability distributions (histograms & KDE) and hypothesis testing in Python.

## Repository Structure

```text
statistics/
├── 01_descriptive_statistics/
│   └── central_tendency.ipynb              # Mean, median, and mode
├── 02_sampling_techniques/
│   └── sampling_methods.ipynb              # Simple random, systematic, stratified, and cluster sampling
├── 03_distributions_and_kde/
│   ├── 00_synthetic_normal_kde.ipynb       # Histogram & KDE on synthetic normal data
│   ├── 01_bell_male_height.ipynb           # Bell-shaped distribution (male height)
│   ├── 02_right_skewed_insurance.ipynb     # Right-skewed distribution (insurance charges)
│   ├── 03_left_skewed_life_expectancy.ipynb # Left-skewed distribution (life expectancy)
│   ├── 04_bimodal_weight_height.ipynb      # Bimodal distribution (weight)
│   ├── 05_outliers_titanic.ipynb           # Distribution with outliers (Titanic fare)
│   ├── histogram_kde_template.ipynb        # Reusable histogram + KDE template
│   └── data/
│       ├── 01_bell_male_height.csv
│       ├── 02_right_skewed_insurance.csv
│       ├── 03_left_skewed_life_expectancy.csv
│       ├── 04_bimodal_weight_height.csv
│       └── 05_outliers_titanic.csv
├── 04_hypothesis_testing/
│   ├── one_sample_t_test.ipynb             # Focused one-sample t-test example
│   └── hypothesis_tests_overview.ipynb     # Z-test, t-test, ANOVA, and Chi-square tests
├── .gitignore
├── README.md
└── requirements.txt
```

## Topics Covered

1. **Descriptive Statistics** (`01_descriptive_statistics/`): Mean, median, and mode with NumPy.
2. **Sampling Techniques** (`02_sampling_techniques/`): Simple random, systematic, stratified, and cluster sampling.
3. **Distributions & KDE** (`03_distributions_and_kde/`): Histograms and Kernel Density Estimation across synthetic normal, bell-shaped, right-skewed, left-skewed, bimodal, and outlier-heavy datasets, plus a reusable template.
4. **Hypothesis Testing** (`04_hypothesis_testing/`): One-sample Z-test, one-sample t-test, one-way ANOVA, and Chi-square test of independence.

## Setup & Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/anany2606/statistics.git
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
