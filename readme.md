# EDA on Social Media

## Introduction

Social media use has become nearly ubiquitous — by 2020, almost 5 billion people were expected to be connected to social platforms. While these technologies offer social and informational benefits, studies also warn of negative effects on young users: impaired attention, memory, sleep, vision, and overall well-being. Educational researchers have increasingly examined how heavy social media use may impact students' health and academic performance.

A recent study at the University of Sharjah investigated these effects, finding that students used social media an average of 3–4 hours per day, and that those with better self-regulation were more capable of managing their usage responsibly.

## Objectives

This exploratory data analysis draws from the Sharjah study and a separate social-media usage dataset to:

1. Summarize how students and young adults are using social media platforms — including time spent, preferred platforms, and usage patterns.
2. Assess associations between usage behavior and well-being indicators — such as self-control, productivity loss, and satisfaction.
3. Compare findings with the Sharjah study to identify common patterns and highlight insights about social media's impact on student life and academic success.

## Methodology

### Data Source

The "Time-Wasters on Social Media" dataset (user-supplied CSV) with 31 columns of demographic and usage attributes for 1,000 users.

### Preprocessing

We verified data types and ranges, then computed summary measures (mean, median, quartiles) for numeric fields. Categorical distributions (platform, reason, etc.) were tallied.

### Analysis Approach

We generated bar charts for categorical variables (platform, usage reasons). We interpret these plots in light of existing research on social media's effects.

### Tools and Libraries Used

- **Python** – Core programming language
- **Pandas** – Data cleaning, preprocessing, and tabular analysis
- **NumPy** – Numerical computations
- **Matplotlib & Seaborn** – Data visualization

## Key Findings

### Platform Preferences

Our analysis shows TikTok as the most popular platform among respondents, followed by Instagram, YouTube, and Facebook.

### Daily Usage Time

The median total time spent on social media was about 152 minutes per day (IQR 78–223 min), which is roughly 2.5 hours. Notably, the Sharjah study similarly reported an average of 3–4 hours/day of use. In our data, 75% of users spent under about 3.7 hours (223 min), and a few heavy users approached 5 hours/day.

### Usage Motivation

62% of respondents cited habit or boredom as their primary reason for using social media. This pattern resonates with the Sharjah participants' report that they mainly used social media to chat with friends and make new connections.

## Analysis Components

### Data Overview

- Shape and structure analysis
- Data types and missing values verification
- Descriptive statistics (mean, median, quartiles)
- First 5 rows examination

### Categorical Analysis

The analysis includes distribution analysis for:

- Gender
- Platform
- Watch Reason
- Addiction Level
- Time Spent On Video
- Frequency
- Video Category
- Location
- Age

### Numerical Analysis

- Box plot of Age distribution
- Histogram of Age distribution
- Distribution of Watch Time with kernel density estimation

### Visualizations

- Count plots for categorical variables
- Donut charts for categorical distributions
- Box plots and histograms for numerical variables
- All visualizations use consistent styling and color palettes

## Conclusion

This Exploratory Data Analysis on the "Time-Wasters on Social Media" dataset successfully summarized the social media usage patterns of young adults and students, aligning with the project's primary objectives.

The findings highlight a pervasive engagement with social platforms, with the median user spending approximately 152 minutes (2.5 hours) per day on social media. While this figure is slightly lower than the 3–4 hours reported in the University of Sharjah study, it still signifies a substantial daily time commitment, raising potential concerns for time management and productivity.

## References

- S. A. Rahman and S. Rahman, "Effects of Social Media Use on Health and Academic Performance among Students at the University of Sharjah," Proceedings of the 44th Annual IEEE International Computer Software and Applications Conference (COMPSAC)
- M. A. Bekalu, T. Sato, and K. Viswanath, "Conceptualizing and Measuring Social Media Use in Health and Well-being Studies: A Systematic Review," Journal of Medical Internet Research.

## Project Files

- `social_media.ipynb` – Jupyter notebook containing the full exploratory data analysis
- `README.md` – This file

## How to Run

1. Ensure you have Python 3.x installed with the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn
   ```

2. Open the Jupyter notebook:

   ```bash
   jupyter notebook social_media.ipynb
   ```

3. Run the cells sequentially to reproduce the analysis and visualizations.

## Dataset Requirements

The analysis expects a CSV file named "Social Media.csv" with the following columns (among others):

- Gender
- Age
- Platform
- Watch Reason
- Addiction Level
- Time Spent On Video
- Frequency
- Video Category
- Location
- Watch Time

## Notes

- The notebook uses Seaborn with a whitegrid style and pastel color palette for consistent visualizations
- All categorical analyses include both frequency counts and percentage ratios
- The analysis is designed to be reproducible and easily extensible for additional variables
