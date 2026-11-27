# Global Demographics & Economic Insights

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black) ![DAX](https://img.shields.io/badge/DAX-Data%20Analysis-blue) ![Data](https://img.shields.io/badge/Data-Gapminder-green)

An interactive Power BI portfolio project exploring population, life expectancy and economic development across 142 countries and five continents between 1952 and 2007.

## Key findings

| Indicator | 2007 value |
|---|---:|
| Population covered | 6.25 billion |
| Countries | 142 |
| Average life expectancy | 67.01 years |
| Average GDP per capita | $11,680.07 |

- Asia accounts for 60.98% of the population represented in 2007.
- Average country-level life expectancy increased from 49.06 years in 1952 to 67.01 years in 2007.
- Oceania recorded the highest country-average GDP per capita ($29,810); Africa recorded the lowest ($3,089). Oceania contains only Australia and New Zealand.
- China and India together account for approximately 2.43 billion people in 2007.
- GDP per capita and life expectancy are positively associated in 2007 (Pearson r = 0.68); this does not establish causation.

## Dataset

[Gapminder dataset documentation](https://jennybc.github.io/gapminder/articles/gapminder.html) · [Download CSV](data/global_demographics.csv)

The dataset contains 1,704 country-year observations: 142 countries, five continents and 12 years (five-year intervals), with no missing values or duplicate country-year keys. The CSV is formatted from the original Gapminder source with the six field names used by the report.

| Field | Description |
|---|---|
| Country | Country name |
| Continent | Continent grouping |
| Year | Observation year |
| Population | Population count |
| LifeExpectancy | Life expectancy at birth, years |
| GDPPerCapita | GDP per person, historical international dollars |

## Dashboard features

- Four KPI cards: population, country count, average GDP per capita and average life expectancy.
- Donut chart: population distribution by continent.
- Bar chart: most populated countries.
- Line chart: historical life expectancy.
- Column chart: GDP per capita by continent.
- Scatter chart: GDP per capita versus life expectancy, sized by population.
- Interactive year, country and continent slicers.

## Technical implementation

Power BI Desktop, Power Query (CSV import, headers and data typing), DAX measures and interactive report visuals. The year-aware measures use the latest year in the current filter context, avoiding summing repeated population observations across years.

<details>
<summary>Five DAX measures</summary>

```dax
Total Population =
VAR ReportYear = MAX(Demographics[Year])
RETURN
    CALCULATE(
        SUM(Demographics[Population]),
        Demographics[Year] = ReportYear
    )
```

```dax
Total Countries =
DISTINCTCOUNT(Demographics[Country])
```

```dax
Average Life Expectancy =
VAR ReportYear = MAX(Demographics[Year])
RETURN
    CALCULATE(
        AVERAGE(Demographics[LifeExpectancy]),
        Demographics[Year] = ReportYear
    )
```

```dax
Average GDP Per Capita =
VAR ReportYear = MAX(Demographics[Year])
RETURN
    CALCULATE(
        AVERAGE(Demographics[GDPPerCapita]),
        Demographics[Year] = ReportYear
    )
```

```dax
Population Share % =
DIVIDE(
    [Total Population],
    CALCULATE(
        [Total Population],
        ALLSELECTED(Demographics[Continent])
    ),
    0
)
```

</details>

## Open the report locally

The dataset and documentation are available in this repository. The original Power BI template (.pbit) and screenshot are pending upload.

When the template is available, open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/), update the CSV path under **Transform data > Data source settings > Change Source** if necessary, apply changes and save as a .pbix file. Select 2007 to compare with the findings above.

## Analytical limitations

- Historical sample ending in 2007; not current demographic statistics or a complete world census.
- Life expectancy and GDP per capita are unweighted country averages.
- Continent averages can conceal country-level variation and different sample sizes.
- Observational associations do not establish causality.

## Skills demonstrated

Power BI · Power Query · DAX · Data validation · Exploratory data analysis · KPI design · Data visualization · Business intelligence · Analytical storytelling
