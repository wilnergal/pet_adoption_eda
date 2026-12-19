# Pet Adoption Speed — Exploratory Data Analysis

## Project overview

This project examines whether first-week adoption varies by animal age, number of photos, and the interaction between age and animal type. The unit of analysis is an adoption listing, which may represent more than one animal.

## Dataset description

[PetFinder.my Adoption Prediction on Kaggle](https://www.kaggle.com/competitions/petfinder-adoption-prediction/data) provides the original data. The analysis uses the competition's `train.csv`, with 14,993 listings and 24 columns. The key variables are age in months (`Age`), species (`Type`), number of photos (`PhotoAmt`), and adoption-time category (`AdoptionSpeed`). Codes 0 and 1 identify listings adopted within seven days.

## Tools and libraries

Python, pandas, NumPy, Matplotlib, and SciPy (used by pandas for Spearman correlation).

## Analysis

The notebook profiles data quality, compares three age outlier rules, summarizes numeric and categorical variables, and examines pairwise relationships with Pearson and Spearman correlations and grouped first-week adoption rates. Robustness checks repeat the analysis using single-animal listings and excluding ages flagged by IQR. The notebook includes manual calculations of the mean, population variance, and population standard deviation.

## Key findings

- First-week adoption was 27.53% for listings aged 0–3 months, 17.75% for listings aged 4–12 months, and 19.95% for listings aged 13 months or older.
- Listings with 3–5 photos had a first-week adoption rate of 25.46%, compared with 17.01% for listings with no photos and 19.09% for those with six or more.
- Among animals aged 0–3 months, first-week adoption was 34.08% for cat listings and 21.95% for dog listings.

![First-week adoption by age group](figures/adoption_by_age.png)

## How to run

1. Open `pet_adoption_eda1.ipynb` in Google Colab.
2. Download `train.csv` from the [Kaggle Data tab](https://www.kaggle.com/competitions/petfinder-adoption-prediction/data). Sign in to Kaggle and accept its data terms if prompted.
3. In Colab, choose **Files → Upload** and select `train.csv`. Upload it again if Colab resets its session.
4. Choose **Runtime → Run all**.

## Limitations

The dataset is observational and comes from a single platform. The file lacks listing dates, listing-view counts, and information about photo quality or when photos were added. The reported rates describe listings in this dataset and do not establish that changing photo count would cause more adoptions.
