# Canal City, Uneven Stays

### Mapping supply, pricing gaps and seasons in Amsterdam's Airbnb market

A data analytics project exploring the Amsterdam Airbnb market through
**MySQL** and **Microsoft Power BI**. The project examines listing
supply, pricing patterns, room types, seasonality, availability, and
review activity, with an interactive four-page dashboard designed to
make neighbourhood-level patterns easier to understand.

------------------------------------------------------------------------

## Project Information

  Field                       Details
  --------------------------- -------------------------------
  **Student Code**            `AF05364352`
  **Student Name**            Kalaiyarasi S
  **Training Organization**   `Anudip Foundation`
  **Course**                  `Data & Business Analysis`
  **Project Name**            Canal City, Uneven Stays
  **Project Type**            Data Analytics
  **Tools**                   MySQL, Microsoft Power BI
  **Dataset Source**          Inside Airbnb -- Amsterdam

> **Before publishing:** Replace the bracketed placeholders above with
> your official student code, training organization, and course name.

------------------------------------------------------------------------

## Overview

Amsterdam's short-term rental market is not evenly distributed across
neighbourhoods. Listings are concentrated in central areas, entire homes
form a leading part of the market, some records have missing or
uncategorised prices, and demand-related activity varies over time.

This project uses Airbnb data to explore these patterns and present them
in a consolidated Power BI dashboard. The dashboard brings together
market supply, pricing, host and room-type composition, availability,
and reviews.

## Problem Statement

The analysis is guided by the following challenges:

-   Airbnb supply is heavily concentrated in central neighbourhoods.
-   Entire homes dominate the market.
-   Some listing prices are missing or uncategorised.
-   Demand-related activity changes considerably from month to month.
-   Availability and review activity vary across listings and
    neighbourhoods.

## Objectives

-   Understand the distribution of Airbnb listings across Amsterdam
    neighbourhoods.
-   Explore room-type composition and the role of entire-home listings.
-   Examine price patterns and identify missing or unknown price values.
-   Review monthly and quarterly changes in listing activity.
-   Explore availability and review patterns by neighbourhood.
-   Present the findings in an interactive, filterable Power BI
    dashboard.

## Dataset

The project uses Amsterdam data from **[Inside
Airbnb](https://insideairbnb.com/get-the-data/)**.

The project presentation identifies these source files:

-   `listings`
-   `calendar`
-   `reviews`
-   `neighbourhoods`

Key fields considered include neighbourhood, room type, price,
availability, reviews, and host information.

**Data note:** The source presentation does not specify a dataset
snapshot date, row counts, or a detailed data dictionary. Refer to the
downloaded Inside Airbnb files for the exact date and field definitions
used in your analysis.

## Tools and Technologies

  -----------------------------------------------------------------------
  Tool                                Purpose
  ----------------------------------- -----------------------------------
  **MySQL**                           Store, query, and work with the
                                      downloaded CSV data

  **Microsoft Power BI**              Build the data model and
                                      interactive dashboard

  **CSV**                             Source data format
  -----------------------------------------------------------------------

## Workflow

The project follows this high-level workflow:

1.  **Download data** -- Obtain the Amsterdam CSV files from Inside
    Airbnb.
2.  **Store and query** -- Load the data into MySQL and explore it with
    queries.
3.  **Clean data** -- Address missing values and prepare the data for
    analysis.
4.  **Model data** -- Build the data model in Power BI.
5.  **Build dashboard** -- Create a four-page dashboard covering the
    main analytical themes.

## Dashboard Pages

The Power BI dashboard is organised into four pages.

### 1. Market Overview

Provides a high-level view of the Amsterdam Airbnb market:

-   Total listings, average price, and total reviews
-   Count of available rooms
-   Listings by neighbourhood
-   Listings by room type and price category

![Pricing and Seasonal Overview Dashboard](screenshots/Page1.png)


### 2. Pricing

Explores listing prices and their distribution:

-   Maximum price
-   Count of null or unknown prices
-   Price totals by neighbourhood and month
-   Amsterdam map visual

![Pricing and Seasonal Overview Dashboard](screenshots/Page2.png)


### 3. Hosts and Room Types

Examines host and accommodation composition:

-   Total hosts and entire-home share
-   Quarterly volume by room type
-   Monthly room-type counts
-   Room-type distribution

![Pricing and Seasonal Overview Dashboard](screenshots/Page3.png)


### 4. Availability and Reviews

Summarises availability and review activity:

-   Availability status breakdown
-   Review category breakdown
-   Neighbourhood review ranking

![Pricing and Seasonal Overview Dashboard](screenshots/Page4.png)


## Key Observations

The project presentation highlights these findings:

-   Listings cluster in central neighbourhoods.
-   Entire homes are the leading room type.
-   Missing prices limit pricing visibility, so price visuals should be
    read with care.
-   Monthly changes show clear seasonality in demand.

These are qualitative observations from the project presentation; no
numerical totals or percentage estimates are stated here.

## Conclusion

The dashboard brings supply, price, seasonality, availability, and
review activity into one view. It provides a consolidated way to explore
Amsterdam's Airbnb market and identify neighbourhood-level patterns that
may be useful to hosts and city planners.

## Future Improvements

The project presentation identifies the following next steps:

-   Compare median prices across neighbourhoods.
-   Track seasonality across a longer period using multiple years of
    data.

Further extensions could include documenting the data snapshot, adding a
detailed data dictionary, and recording the cleaning and transformation
rules used in the analysis.

## Data Source and Attribution

-   **Provider:** Inside Airbnb
-   **Geography:** Amsterdam
-   **Data portal:**
    [insideairbnb.com/get-the-data](https://insideairbnb.com/get-the-data/)

The dataset is provided by Inside Airbnb. Please review the provider's
current terms and attribution guidance before redistributing the
underlying data.

## Repository Contents

A suggested GitHub repository structure is shown below. Adjust the names
to match the files you actually publish.

``` text
canal-city-uneven-stays/
├── README.md
├── data/
│   └── (optional: add source-data instructions; avoid committing large or restricted raw files)
├── sql/
│   └── (add MySQL scripts, if available)
├── powerbi/
│   └── (add the Power BI .pbix file, if available)
└── screenshots/
    └── (add dashboard screenshots, if available)
```

## How to Explore the Project

1.  Clone or download this GitHub repository.
2.  Review the dataset source and obtain the relevant Amsterdam CSV
    files from Inside Airbnb.
3.  If SQL scripts are included, run them in MySQL after configuring the
    required database and tables.
4.  Open the Power BI report (`.pbix`) if it is included.
5.  If prompted, update the data-source paths or database connection
    settings to match your environment.
6.  Use the dashboard filters and visuals to explore the market themes
    described above.

> The repository structure and exploration steps are a guide. Include
> the SQL scripts, Power BI report, and screenshots in the repository
> only if they are part of your actual project submission.

------------------------------------------------------------------------

## Author

**Kalaiyarasi S**\
Data Analytics Project -- *Canal City, Uneven Stays*

------------------------------------------------------------------------

*This README is based on the project presentation supplied with the
project. Update the author and repository placeholders and add actual
project assets before publishing to GitHub.*
