# Zomato Restaurant Data: Exploratory Data Analysis

Exploratory data analysis of a Zomato restaurant dataset using Python. The project looks at restaurant categories, customer votes, ratings, online ordering, table booking and the approximate cost for two people, and then tests how reliable the headline findings are.

**Tools:** Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

---

## Objectives

- Inspect the dataset structure and summary statistics
- Clean the data (rating conversion, column names, missing values, duplicates)
- Compare restaurant types by count, votes, average rating and cost
- Explore ratings against votes and online-ordering availability
- Go beyond basic summaries to check how robust the findings are

## Dataset

`zomato_data.csv` contains **148 rows and 7 columns**; each row is one restaurant record.

| Column | Meaning |
| --- | --- |
| `Restaurant Name` | Name of the restaurant (145 unique names) |
| `Online_Order` | Whether online ordering is available (Yes / No) |
| `Book_Table` | Whether table booking is available (Yes / No) |
| `Rate` | Rating as text, e.g. `4.1/5` (converted to a number) |
| `Votes` | Number of customer votes |
| `Approx_Cost(For Two People)` | Approximate cost for two (currency not stated in the file) |
| `Listed_In(Type)` | Category: Buffet, Cafes, Dining or other |

## Data Cleaning

1. Convert `Rate` from text (`4.1/5`) to a numeric value
2. Standardise column names to lowercase
3. Rename the cost column to `approx_cost`
4. Check for missing values and duplicates

**Result:** no missing values and no fully duplicated rows. However, three restaurants (Onesta, San Churro Cafe, Cafe Nova) appear twice with identical ratings, votes and cost but under two different categories, so category vote totals are slightly inflated. The effect is analysed in the report.

## Business Questions Answered

1. How many votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the most votes?
4. Is there a relationship between ratings and votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common?
7. What ratings do restaurants most commonly receive?
8. Which type has the highest average cost for two?
9. Do restaurants with online ordering have higher ratings?
10. Which types have more records without online ordering?

## Key Findings

- **Dining dominates the sample:** 110 of 148 records (74.3%) and 20,363 of 39,192 votes, yet it has the lowest average rating (3.57), the lowest average cost for two (357) and the lowest median votes per restaurant (28).
- **Engagement is concentrated:** the median restaurant has 43.5 votes against a mean of 264.8. 33 records (22.3%) have zero votes; all are Dining records without online ordering.
- **Top by votes:** Empire Restaurant (4,884) and Meghana Foods (4,401).
- **Ratings and votes are positively related:** Pearson r = 0.49, Spearman rho = 0.65. This is an association, not proof of causation.
- **Online ordering and ratings:** records with online ordering average 3.86 vs 3.49 without (p < 0.001). The gap appears inside every category (+0.25 to +0.48), but it shrinks to about +0.11 once vote counts are taken into account, so much of it overlaps with popularity.
- **Table booking is rare:** only 8 records (5.4%) offer it. They are rated higher (4.19 vs 3.60) and cost more, but 8 records is a small base.
- **Cost:** Buffet (about 671) and other (about 669) are the most expensive, versus 357 for Dining. Both groups are tiny (7 and 8 records).
- **Typical rating:** mean 3.63, median 3.7, mode 3.8; 83.8% of records are rated between 3.2 and 4.2.

## Limitations

- Results describe these 148 records only and should not be generalised to all Zomato restaurants.
- The data shows association, not causation.
- Three restaurants are listed under two categories.
- Buffet and other have very few records, so their rankings are indicative.
- Ratings with zero votes exist and should be treated cautiously.
- Currency and city of the cost figures are not stated.

## Repository Structure

```
.
├── zomato_data.csv                # Dataset
├── zomato_EDA_project.ipynb       # Analysis notebook
├── Zomato_EDA_Project_Report.pdf  # Full written report with charts
├── Zomato_EDA_Presentation.pptx   # Project presentation slides
└── README.md
```

## How to Run

```bash
git clone <your-repo-url>
cd <your-repo-folder>
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook zomato_EDA_project.ipynb
```

Keep `zomato_data.csv` in the same folder as the notebook.

## Next Steps

- Assign each restaurant a single category before reporting category totals
- Flag or exclude ratings with zero or very few votes
- Report medians alongside means for votes, and use a log scale for vote charts
- Fit a model with category, votes and cost together to separate the effect of online ordering from popularity
- Add location and cuisine fields, if available, to explain why Dining ratings are lower

## Author

**Your Name** · [LinkedIn](https://www.linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)
