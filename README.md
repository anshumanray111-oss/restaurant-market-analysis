# Restaurant Market and Performance Analysis

A Python exploratory analysis of restaurant listings, covering cuisine popularity, city distribution, pricing, delivery availability, ratings, geographic patterns, and multi-location restaurants.

**Project by:** Anshuman Ray

## Project overview

The analysis uses two Jupyter notebooks to examine 9,551 restaurant listings across 21 fields. It combines data quality checks, careful treatment of unrated records, descriptive statistics, and visualizations to summarize patterns in the dataset.

The notebooks cover:

- Cuisine popularity and city-level listing patterns
- Price range distribution and online delivery availability
- Rating and vote distributions
- Cuisine combinations and geographic distribution
- Potential multi-location restaurant groups

## Dataset

The CSV is not included in this repository. Place a copy of the restaurant dataset in the `data/` folder with the filename `Dataset_real.csv`.

Expected location:

```text
data/
└── Dataset_real.csv
```

The analysis preserves the original rows during cleaning. Missing cuisine values are handled within the relevant calculations, unrated records are identified before rating summaries, and invalid coordinates are excluded only from geographic visualization.

## Key findings

- North Indian, Chinese, and Fast Food are the most frequently listed cuisines.
- New Delhi has the largest number of restaurant listings in the dataset.
- Price ranges 1 and 2 make up about 79.1% of listings.
- Online delivery is listed for 25.66% of restaurants. The average rating is 3.467 for restaurants without online delivery and 3.381 for those with it. This is an observed difference and does not show that delivery causes rating changes.
- The 3.0–4.0 rating band contains the largest share of rated restaurants (59.27%).
- Vote counts are strongly right-skewed: the mean is about 156, compared with a median of 31.
- Repeated restaurant names can indicate potential multi-location groups, but matching names alone do not confirm common ownership.

## Repository structure

```text
Restaurant-Market-Analysis/
├── data/
│   └── README.md
├── notebooks/
│   ├── Restaurant_Market_Overview.ipynb
│   └── Restaurant_Performance_Insights.ipynb
├── outputs/
│   ├── Demo_Video_Script.md
│   └── LinkedIn_Post.md
├── README.md
└── requirements.txt
```

## Run the notebooks

1. Clone this repository and open its folder.
2. Create and activate a virtual environment.
3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Add `Dataset_real.csv` to the `data/` folder.
5. Start Jupyter and open either notebook:

   ```bash
   jupyter notebook
   ```

## Methods and limitations

The notebooks use Python, pandas, NumPy, Matplotlib, Seaborn, and Jupyter. They compute results from the supplied data rather than hardcoding metrics. Rating comparisons are descriptive, geographic summaries depend on valid coordinates, and results reflect the coverage and quality of this dataset. Observational differences should not be interpreted as causal effects.
