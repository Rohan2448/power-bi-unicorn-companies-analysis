# Analysis of Unicorn Companies (as of April 2022)

An interactive Power BI report that explores unicorn companies (private companies valued at more than $1Bn) by valuation, funding, industry, location and the time they took to reach a $1Bn valuation.

**[View the live report](https://app.powerbi.com/view?r=eyJrIjoiZWI4MzAzZDUtZDg1ZS00YTZlLWI5NWMtMzkyYmM3NWMxYTNkIiwidCI6IjkxMWFiMzZiLWVjMGUtNGM5Ny04ZjJlLWVlNWY5NTQ3MzRmMiJ9)**

> [!TIP]
> **▶️ Play the video for a quick tour of the report**


https://github.com/user-attachments/assets/3e77cc0d-ed49-4444-b47d-22c40c04b8cd


## Project overview
A unicorn is a privately held company valued at more than $1 billion. This project analyses 1,074 unicorns as of April 2022 to understand where they are based, which industries they belong to, how much they have raised and how quickly they reached a $1Bn valuation. It answers questions such as:

- How many companies became unicorns each year?
- How long does it usually take a company to reach a $1Bn valuation?
- Which industries have the highest valuations, and how does their funding compare?
- Which continents and countries have the most unicorns?
- Which company has the highest valuation?

## Key insights derived
- **Overall:** As of April 2022, there were 1,074 unicorns with a combined valuation of $3.71T. Together they had raised $591.82bn in funding, and the average unicorn was valued at $3.46bn.
- **Boom year:** 2021 was a record year, with 520 companies reaching a $1Bn valuation. That's more than four times the number in any earlier year.
- **Time to $1Bn:** Companies took 7 years on average to reach a $1Bn valuation, and most did it in 4 to 6 years.
- **Industries:** Fintech leads in both number of unicorns (224) and total valuation ($882bn).
- **Continents and countries:** North America has the most unicorns (589), followed by Asia (310) and Europe (143). The United States alone has more than half of all unicorns (562), followed by China (173) and India (65).
- **Highest valuation:** Bytedance is the highest valued company, at $180bn.

## Report pages
The report has two pages: a summary of the key insights and a detailed table of the unicorn companies.

**Summary page**

![Summary page](Images/report-screenshot-unicorn-companies-summary.jpg)

**Details page**

![Details page](Images/report-screenshot-unicorn-companies-details.jpg)

## Dataset
[Unicorn Companies](https://mavenanalytics.io/data-playground/unicorn-companies), from Maven Analytics. One flat file with one row per company.

In Power Query, valuation and funding were converted to numbers, an index column was added as the company key, duplicate industry spellings were merged, and one invalid years-to-$1Bn value was set to blank.

## Data model
The flat file was reshaped into a star schema. The fact table has one row per company.

- `fact_unicorn_companies`
- `dim_industry`
- `dim_location`
- `dim_calendar`

The Select Investors field is kept as text in the fact table, because it lists only up to four investors per company. All relationships are one-to-many with single-direction filtering.

**Semantic model**

![Semantic model](Images/semantic-model-screenshot-unicorn-companies.jpg)

## DAX measures
**Total Valuation:** The combined valuation of the companies, based on the current filters.
```dax
Total Valuation =
SUM ( fact_unicorn_companies[valuation ($)] )
```

**Total Funding:** The total funding raised by the companies, based on the current filters. Companies with no funding value are excluded.
```dax
Total Funding =
SUM ( fact_unicorn_companies[funding ($)] )
```

**Number Of Companies:** Counts the distinct unicorn companies, based on the current filters.
```dax
Number Of Companies =
DISTINCTCOUNT ( fact_unicorn_companies[unicorn_company_id] )
```

**Avg Valuation:** The average valuation per company, based on the current filters.
```dax
Avg Valuation =
AVERAGE ( fact_unicorn_companies[valuation ($)] )
```

**Avg Years For 1Bn:** The average number of years companies took from founding to a $1Bn valuation, based on the current filters.
```dax
Avg Years For 1Bn =
AVERAGE ( fact_unicorn_companies[years_to_reach_1bn] )
```

**Most Valued Company:** The company with the highest valuation, based on the current filters. Ties are broken alphabetically.
```dax
Most Valued Company =
SELECTCOLUMNS (
    TOPN (
        1,
        ADDCOLUMNS (
            SUMMARIZE ( fact_unicorn_companies, fact_unicorn_companies[company] ),
            "Valuation", [Total Valuation]
        ),
        [Total Valuation], DESC,
        fact_unicorn_companies[company], ASC
    ),
    [company]
)
```

## Report features
**Summary page**
- KPIs: most valued company, total valuation, total funding, total companies, average valuation and average years to reach $1Bn
- Number of companies reaching $1Bn by year
- Histogram of companies by years taken to reach $1Bn
- Funding received vs valuation by industry
- Distribution of companies by continent and country

**Details page**
- Table of details about the unicorn companies such as year founded, valuation, funding, years to reach $1Bn, the month and year they reached $1Bn, industry, continent, country, city and select investors

**Both pages**
- Slicers for continent, country, year founded, year to reach $1Bn and industry, plus a reset button
- Drill through from the summary page to the details page, with a back button to return

## Tools
Power BI Desktop · Power Query · DAX · Power BI Service

---
Created by Rohan Arabatti
