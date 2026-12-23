# Amsterdam Airbnb Dashboard

## Finding Underpriced Airbnb Stays and Seasonal Demand Patterns in Amsterdam

An interactive data analytics project that explores Airbnb listings in
Amsterdam to understand pricing patterns, neighbourhood-level
differences, room types, availability, host activity, and guest reviews.
The project aims to help hosts compare prices with similar listings,
identify potential underpriced stays, and understand seasonal demand
patterns.

------------------------------------------------------------------------

## Author & Project Details

  -----------------------------------------------------------------------
  Field                               Details
  ----------------------------------- -----------------------------------
  **Student Code**                    `AF05364352`

  **Student Name**                    Kalaiyarasi S

  **Training Organization**           `Anudip Foundation`

  **Course**                          `Data & Business Analytics`

  **Project Name**                    From Listings to Revenue -- Finding
                                      Underpriced Airbnb Stays and
                                      Seasonal Demand Patterns in
                                      Amsterdam
  -----------------------------------------------------------------------

> **Before publishing:** Replace the three bracketed placeholders above
> with your official student code, training organization, and course
> details.

------------------------------------------------------------------------

## Project Overview

Airbnb offers short-term stays across Amsterdam's neighbourhoods.
Listing prices and demand can vary by location, room type, and season.
This project brings listing, calendar, review, and neighbourhood data
together in an interactive Power BI dashboard.

The analysis focuses on: - Understanding factors associated with listing
prices and demand. - Exploring guest satisfaction through review
information. - Identifying listings that may be underpriced relative to
comparable stays. - Highlighting areas and periods that may offer hosts
opportunities to improve revenue. - Showing the distribution of
short-term rental listings across neighbourhoods.

## Problem Statement

The Airbnb market is large and uneven. Prices, demand, and listing
characteristics differ across the city, making it difficult for hosts to
price their properties appropriately. It can also be challenging to
understand where short-term rentals are concentrated.

This project uses data analysis and visualisation to make these patterns
easier to explore.

## Objectives

1.  Analyse factors that influence listing prices and demand.
2.  Understand guest satisfaction using review data.
3.  Identify potentially underpriced accommodation listings.
4.  Explore opportunities for hosts to improve pricing and revenue.
5.  Examine listing concentration and variation across neighbourhoods.

## Dataset

The project presentation identifies **Inside Airbnb** as the data
source:

-   **Source:** [Inside Airbnb -- Get the
    Data](https://insideairbnb.com/get-the-data/)
-   **City:** Amsterdam
-   **Release date stated in the project material:** 16 September 2026
-   **Data files:** Listings, calendar, reviews, and neighbourhoods

The dataset is intended to support analysis of listing details, prices,
availability, host information, reviews, and neighbourhood patterns.

> **Data note:** Use the exact Amsterdam data release and files used in
> your analysis when reproducing the project. The date above is
> transcribed from the project presentation.

## Tools & Technologies

  -----------------------------------------------------------------------
  Tool                                Purpose
  ----------------------------------- -----------------------------------
  **MySQL Workbench**                 Importing, cleaning, querying, and
                                      exploring the data using SQL

  **Power BI**                        Building interactive dashboards and
                                      visualising analytical findings

  **CSV files**                       Source format for the Inside Airbnb
                                      datasets
  -----------------------------------------------------------------------

## Project Workflow

1.  **Collect data** -- Obtain the listings, calendar, reviews, and
    neighbourhood CSV files.
2.  **Import data** -- Load the CSV files into MySQL.
3.  **Clean data** -- Review missing values, correct data types, and
    standardise price formats.
4.  **Explore data** -- Use SQL queries to examine pricing,
    availability, room types, hosts, reviews, and neighbourhood
    patterns.
5.  **Build dashboards** -- Create interactive Power BI report pages.
6.  **Interpret findings** -- Summarise insights and develop
    data-informed recommendations.

## Dashboard Structure

The Power BI report is organised into four analytical pages.

### 1. Pricing and Seasonal Overview

This page provides a high-level view of the listings and their
distribution.

![Pricing and Seasonal Overview Dashboard](screenshots/Page1.png)


Key elements: - Total listings and average price. - Total review
count. - Room availability. - Listings by neighbourhood. - Room type
distribution. - Listings by price category.


### 2. Price and Neighbourhood

This page explores how prices vary across locations and over time.

![Price and Neighbourhood Dashboard](screenshots/Page2.png)

Key elements: - Maximum price. - Count of listings with unknown price. -
Price by neighbourhood. - Price by month. - Geographic map of listings.

### 3. Hosts and Room Types

This page examines host activity and the distribution of accommodation
types.

![Hosts and Room Types Dashboard](screenshots/Page3.png)

Key elements: - Total number of hosts. - Occupancy by room type. - Hosts
by room type and season. - Month-wise room type patterns. - Listings by
room type.

### 4. Availability and Reviews

This page brings together availability and guest feedback indicators.

![Availability and Reviews Dashboard](screenshots/Page4.png)

Key elements: - Available room types. - Number of reviews. - Listings by
availability status. - Listings by review category. - Neighbourhood
review ranking.

## Expected Outcomes

The project is intended to make it easier to: - Compare a listing's
price with similar accommodation. - Identify peak and low-demand
periods. - Locate neighbourhoods with high concentrations of rentals. -
Explore guest review patterns and areas where listing quality may
improve. - Support more informed pricing decisions by hosts and clearer
short-term rental planning.

## Repository Structure

A suggested GitHub repository layout is shown below. Adjust the folder
and file names to match the files you actually publish.

``` text
airbnb-amsterdam-analytics/
├── README.md
├── data/
│   ├── listings.csv
│   ├── calendar.csv
│   ├── reviews.csv
│   └── neighbourhoods.csv
├── sql/
│   └── analysis_queries.sql
├── powerbi/
│   └── airbnb_amsterdam_dashboard.pbix
├── screenshots/
│   ├── pricing-seasonal-overview.png
│   ├── price-neighbourhood.png
│   ├── hosts-room-types.png
│   └── availability-reviews.png
└── docs/
    └── project-presentation.pdf
```

Only add files and folders that are part of your actual repository. Do
not upload raw data unless its licence and sharing terms permit
redistribution.

## How to Use

1.  Clone or download this repository.
2.  Obtain the relevant Amsterdam datasets from [Inside
    Airbnb](https://insideairbnb.com/get-the-data/), if they are not
    included.
3.  Import the CSV files into MySQL Workbench.
4.  Apply the data-cleaning and SQL analysis steps used in the project.
5.  Open the Power BI `.pbix` report in Power BI Desktop.
6.  If prompted, update the data-source paths and refresh the report.

**Requirements:** MySQL Workbench, Power BI Desktop, and the project CSV
datasets.

## Key Considerations

-   Confirm that the dataset release matches the one used to build the
    dashboard.
-   Check missing, unknown, and unusually high price values before
    drawing conclusions.
-   Treat an "underpriced" listing as a candidate for further
    comparison, not automatically as a proven revenue opportunity.
-   Review seasonality and neighbourhood differences in context; the
    dashboard describes patterns in the supplied data and does not by
    itself establish causation.
-   Respect Inside Airbnb's data terms and applicable privacy
    requirements when sharing data or derived outputs.

## Conclusion

This project combines Airbnb listing, price, availability, host,
neighbourhood, and review information in a Power BI dashboard. By making
these dimensions easier to explore together, it aims to support
better-informed host pricing decisions and a clearer understanding of
short-term rental patterns in Amsterdam.

## Data Source

-   [Inside Airbnb -- Get the
    Data](https://insideairbnb.com/get-the-data/)

------------------------------------------------------------------------

## Project Material Verification Note

The supplied presentation describes the project and dataset as
Amsterdam-focused. However, the dashboard screenshots embedded in that
presentation visibly contain the title **"NYC Airbnb Pricing & Seasonal
Analysis."** Verify the report title, filters, and underlying city data
before publishing screenshots or the Power BI file as an Amsterdam
dashboard.

------------------------------------------------------------------------

*Created as a student data analytics project by Kalaiyarasi S.*
