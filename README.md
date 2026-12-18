# Google Play Store App Insights Dashboard

An interactive **Power BI** project that explores the Google Play Store
app market through app-level analysis of installs, ratings, reviews,
pricing, size, content ratings, categories, genres, and update history.

<p align="center">
  <img src="Dashboard.png" alt="Google Play store App Insights PowerBI Dashboard" width="1000">
</p>

## Project Overview

The objective of this project is to turn the Google Play Store dataset
into an interactive business intelligence report. The report helps users
compare app performance, understand user engagement, explore the
free-versus-paid app mix, and identify patterns across app categories
and content ratings.

The report is organised into three pages:

1.  **Executive Dashboard** -- a high-level overview of the app market.
2.  **Basic Analysis** -- foundational descriptive analysis and
    comparisons.
3.  **Advanced Analysis** -- deeper analysis of relationships,
    distributions, and app performance.

## Tools and Technologies

-   **Power BI Desktop** -- data modelling, DAX measures,
    visualisations, and report interactivity.
-   **Power Query** -- data cleaning, transformation, and preparation.
-   **DAX** -- calculated measures and analytical metrics.
-   **Microsoft Excel** -- source-data inspection and preparation.

## Dataset

The project uses a Google Play Store apps dataset containing fields such
as:

-   App name
-   Category and genre
-   Rating
-   Reviews
-   Installs
-   App type (Free or Paid)
-   Price
-   Size
-   Content rating
-   Last updated date

The prepared app-level dataset contains approximately **9,657 unique
apps** after cleaning and deduplication. Counts and metrics may vary if
a different source-data version or cleaning approach is used.

> **Data limitation:** Install values in the source are reported in
> threshold bands (for example, `10,000+`). The numeric install field
> represents the stated threshold, not an exact download count. Analyses
> using installs should therefore be interpreted as approximate.

## Data Preparation

The data was prepared in Power Query before building the report. Key
preparation steps included:

1.  Removing records with missing or invalid app names.
2.  Retaining valid app types (`Free` and `Paid`).
3.  Removing exact duplicate records.
4.  Keeping one record per app for app-level analysis, using the latest
    `Last Updated` record where duplicates existed.
5.  Converting review counts into numeric values.
6.  Creating a numeric installs field by removing commas and the `+`
    symbol.
7.  Creating a numeric price field by removing the currency symbol.
8.  Converting app sizes into megabytes:
    -   Values in MB were retained as MB.
    -   Values in KB were converted to MB.
    -   `Varies with device` was kept as blank rather than treated as
        zero.
9.  Keeping missing ratings as blank so they are not incorrectly counted
    as zero.
10. Trimming and cleaning text fields used in report visuals.

### Important interpretation notes

-   Install counts are approximate because the original values are
    minimum thresholds.
-   Apps with `Varies with device` do not have a numeric size and are
    excluded from size-based calculations.
-   The dataset provides a last-updated date for each app, not a full
    history of update events. It cannot reliably show the time interval
    between consecutive updates.
-   The dataset does not contain review text, so text-based sentiment
    analysis is outside the scope of this project.
-   Where one row per app is used, app-level counts should use distinct
    app counts where appropriate.

## Report Pages and Analysis

### 1. Executive Dashboard

The main page provides a compact overview of the market, including:

-   Total apps
-   Average app rating
-   Total installs (approximate)
-   Total reviews
-   Free-app share
-   Top categories by installs
-   Free versus paid app distribution
-   Average rating by category
-   Content-rating distribution by app type
-   App-size groups compared with average installs
-   Most-reviewed apps

Interactive slicers can be used to filter the report by category, app
type, content rating, and update year.

### 2. Basic Analysis

The basic analysis page covers descriptive questions such as:

-   Overall app count and average rating
-   App distribution by category
-   Apps with ratings of 4.0 and above
-   Free versus paid app distribution
-   Content-rating distribution
-   App-size distribution
-   Average app size by category
-   Categories with the highest installs
-   App review and rating comparisons

### 3. Advanced Analysis

The advanced analysis page explores relationships and more detailed
comparisons, including:

-   Relationship between installs and ratings
-   Average ratings across categories
-   Paid-app price versus rating
-   Ratings across content-rating groups
-   Genres with more than one million installs
-   App update-year distribution
-   App size versus installs
-   Review leaders and their ratings
-   Content-rating mix for free and paid apps

The exact visuals can be selected based on readability and the question
being answered. For example, app-size groups can be compared with a
column chart, while a correlation measure can provide a separate
statistical summary.

## Key Measures

Illustrative DAX measures used in the report:

``` dax
Total Apps =
DISTINCTCOUNT('GooglePlayStore'[App])
```

``` dax
Average Rating =
AVERAGE('GooglePlayStore'[Rating])
```

``` dax
Total Reviews =
SUM('GooglePlayStore'[Reviews_num])
```

``` dax
Total Installs =
SUM('GooglePlayStore'[Installs_Num])
```

``` dax
Free Apps =
CALCULATE(
    [Total Apps],
    'GooglePlayStore'[Type] = "Free"
)
```

``` dax
Paid Apps =
CALCULATE(
    [Total Apps],
    'GooglePlayStore'[Type] = "Paid"
)
```

``` dax
Apps Rated 4+ =
CALCULATE(
    [Total Apps],
    'GooglePlayStore'[Rating] >= 4
)
```

``` dax
Average Installs =
AVERAGE('GooglePlayStore'[Installs_Num])
```

> Update table and column names in the formulas if your Power BI model
> uses different names.

## Selected Findings

The prepared dataset analysis produced the following indicative
findings:

  Metric                                          Result
  ------------------------------- ----------------------
  Unique apps                                      9,657
  Free apps                                        8,903
  Paid apps                                          754
  Average rating                                    4.17
  Apps rated 4.0 or above                          6,287
  Most common content rating                    Everyone
  Apps last updated in 2018                        6,285
  Install-rating correlation        Approximately +0.040
  Size-install correlation          Approximately +0.134
  Paid price-rating correlation     Approximately -0.114

Additional observations:

-   **Events** had the highest average rating among categories, at
    approximately **4.44**.
-   **Art & Design** and **Education** also had high average ratings.
-   **Communication, Game, Family, Tools, and Productivity** were among
    the leading categories by installs.
-   The size-install correlation was very weak and positive; app size
    alone is not a strong indicator of install performance.
-   The install-rating correlation was close to zero, indicating almost
    no linear relationship in this dataset.
-   The paid price-rating relationship was weakly negative.

These are descriptive findings, not evidence that one factor causes
another. Correlations are approximate because install values are
threshold-based.

## Interactivity and User Experience

The report is designed to support exploration through:

-   Slicers for category, app type, content rating, and update year.
-   Cross-filtering and highlighting between visuals.
-   Tooltips with supporting metrics.
-   Page navigation between the executive, basic, and advanced report
    pages.
-   A reset-filters bookmark or button.

## How to Use the Project

1.  Open the `.pbix` report in **Power BI Desktop**.
2.  Use the slicers to filter by category, type, content rating, or
    update year.
3.  Select chart elements to cross-filter other visuals.
4.  Hover over chart elements to view tooltip details.
5.  Navigate between the Executive Dashboard, Basic Analysis, and
    Advanced Analysis pages.
6.  Clear or reset filters to return to the full dataset view.

## Suggested Repository Structure

``` text
Google-Play-Store-App-Insights/
│
├── README.md
├── data/
│   └── Google_Play_App_Insights_Cleaned_Answers.xlsx
├── powerbi/
│   └── Google_Play_Store_App_Insights.pbix
├── screenshots/
│   └── dashboard-overview.png
└── docs/
    └── data-dictionary.md
```

Only include files in the repository that you are permitted to share. If
the dataset has a separate licence or usage restriction, include the
source and licence details.

## Future Improvements

-   Add a more detailed drill-through page for individual apps.
-   Compare median installs with average installs to reduce the
    influence of highly popular apps.
-   Analyse log-transformed installs to handle the highly skewed install
    distribution.
-   Add category-level benchmarks and ranking measures.
-   Add a documented data dictionary and refresh instructions.
-   Incorporate review text from a suitable additional dataset if
    sentiment analysis is required.

## Conclusion

This project demonstrates an end-to-end Power BI workflow: data
cleaning, transformation, DAX calculations, visual analysis, and
interactive dashboard design. It provides a structured view of
app-market composition and performance while making the limitations of
the source data explicit.

------------------------------------------------------------------------

**Project:** Google Play Store App Insights Dashboard\
**Primary tool:** Microsoft Power BI\
**Analysis focus:** App performance, ratings, installs, reviews,
pricing, size, and content ratings
