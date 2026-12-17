# Restaurant Data Analysis — Demo Presentation Script

**Presenter:** Anshuman Ray  
**Target duration:** 5–7 minutes

## Outline

- Introduction and project scope
- Dataset and preparation
- Market overview
- Ratings, cuisine combinations, geography, and restaurant groups
- Findings, limitations, and conclusion

## Script

### Introduction

*(Show the repository README and project title.)*

“Hello, I’m Anshuman Ray. This project explores a multi-country restaurant listings dataset using Python. I analyzed cuisine popularity, city distribution, pricing, online delivery, ratings, geographic patterns, and restaurants that appear across multiple locations.

The work uses pandas and NumPy for data preparation and analysis, and Matplotlib and Seaborn for visualizations. Folium is used where available for interactive geographic views.”

### Dataset and preparation

*(Open a notebook and show the dataset overview and data quality checks.)*

“The dataset contains 9,551 restaurant listings and 21 columns, including cuisines, city, price range, delivery availability, ratings, votes, and coordinates.

Before summarizing the data, I checked missing values and duplicates, standardized selected text fields, and treated zero ratings marked ‘Not rated’ as unrated records. I retained those records in the main dataset and excluded them from rating averages. For maps, I filtered out records with invalid zero coordinates.”

### Market overview

*(Show cuisine, city, price, and delivery charts.)*

“Cuisine entries can contain more than one value, so I split them before calculating the most common cuisines. North Indian, Chinese, and Fast Food appear most often.

New Delhi has the largest number of listings. I also compare city-level ratings with sample sizes in view, since a high average based on very few restaurants can be misleading.

Price ranges 1 and 2 account for about 79.1% of listings. Online delivery is available for 25.66% of restaurants. In this dataset, the average rating is 3.467 for restaurants without online delivery and 3.381 for those with delivery. This is a descriptive association; it does not establish a causal relationship.”

### Ratings and broader patterns

*(Show the rating, vote, cuisine combination, map, and restaurant group sections.)*

“The 3.0–4.0 band is the largest group among rated restaurants, representing 59.27%. Votes are strongly right-skewed: the mean is about 156 while the median is 31, so a relatively small number of listings receive many votes.

For cuisine combinations, I treat each full combination as a unit and normalize its spelling and order before counting. The geographic view uses valid coordinates only. Repeated restaurant names across locations are described as potential multi-location groups, because matching names alone do not prove common ownership.”

### Conclusion

*(Return to the README or show the final notebook summaries.)*

“This project demonstrates a reproducible exploratory analysis workflow: check data quality, choose appropriate subsets for each metric, visualize patterns, and interpret the results with their limitations in mind.

The notebooks, setup instructions, and presentation materials are available in the repository. Thank you for watching.”
