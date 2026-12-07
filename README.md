![Global Knowledge Index 2023](gki-banner.jpeg)

# Global Knowledge Index 2023

How do 133 countries rank on the seven knowledge pillars, and where does Egypt sit?

## The question

How do the 133 countries in the Global Knowledge Index 2023 score across its seven pillars, and where does Egypt fall on each one?

## The data

The Global Knowledge Index 2023, built by UNDP's Regional Bureau for Arab States with the Mohammed bin Rashid Al Maktoum Knowledge Foundation and running since 2017: 133 countries scored on seven sub-indices, with the enabling environment weighted apart from the rest. The index is meant to make the link between knowledge and development measurable, within UNDP's definition of human development and the 2030 Agenda.

The index data itself is not in this repository. The work starts from the published scores and is written up in two documents: the presentation (`gki-slides.pdf`) and the report (`gki-report.pdf`).

## The method

The report sets the work out as the standard steps for building a composite indicator.

**1. The theoretical framework.** Knowledge is broken into its parts rather than treated as one number, which is what makes the seven sub-indices: pre-university education, technical and vocational education and training, higher education, research, development and innovation, ICT, economy, and enabling environment. Each covers a different piece of the knowledge system: pre-university education runs from pre-primary to the end of secondary; TVET covers training and qualifications at professional level; higher education supplies the human capital industries need; RDI covers generating, spreading and applying knowledge; ICT stands for the growing digital economy; economy is the capacity to keep pace with global change, which the pandemic made plain; enabling environment holds the political, economic, social and institutional factors the others depend on.

**2. Preliminary data treatment.** A sub-indicator missing for half the countries is dropped from the calculation; missing values are never estimated and never set to zero. Outliers are found with skewness and kurtosis rather than the more common interquartile range or Z-score: a variable with skewness above 2.25 and kurtosis 3.5, or with skewness and kurtosis above 10, needs treatment, and 30 variables did. Variables with fewer than five outliers go through Winsorization until skewness and kurtosis land in range. With more than five outliers, or when Winsorization is not enough, positive skew gets a logarithmic transformation and negative skew a second or third power. Where the logarithm alone still does not bring the variable into range, a logarithmic median and normalisation are applied.

**3. Normalisation.** Every variable is rescaled to 0-100 with the max-min method, so variables in different units can be compared, with higher meaning better:

    normalised value = (country value - minimum sample value) / (maximum sample value - minimum sample value) x 100

A variable that moves inversely with the index uses the flipped form, subtracting the country value from the maximum instead.

**4. Weighting.** Weighting is not fixed across the index in principle; in the absence of evidence that the components differ in importance, all sub-indices carry equal weight across every level except the enabling environment indicator. In the report's worked calculations each pillar is weighted 0.15 and the enabling environment 0.1.

**5. Aggregation.** Two methods are compared: the additive method, summing each value times its weight, and the geometric method, multiplying the weighted powers of the values.

**6. Uncertainty and sensitivity.** There are no missing values to impute. The two aggregation methods give different numbers but the same ranking, so the choice of method does not change the ranks, and on that basis the report treats the result as having no uncertainty.

## Normalised scores

Five countries on the index and on each of its seven pillars:

| Indicator | Switzerland | UAE | Spain | Egypt | Chad |
|---|---|---|---|---|---|
| Global Knowledge Index | 69.09 | 60.47 | 59.03 | 42.55 | 23.2 |
| Pre-university education | 84.49 | 76.16 | 79.09 | 64.75 | 18.43 |
| TVET | 62.16 | 69.09 | 59.73 | 55.88 | 28.37 |
| Higher education | 68.63 | 51 | 55.44 | 37.72 | 26.86 |
| RDI | 54.31 | 37.87 | 37.41 | 24.01 | 18.28 |
| ICT | 70.17 | 69.99 | 61.99 | 39.75 | 19.07 |
| Economy | 68.97 | 66.94 | 60.38 | 45.9 | 28.7 |
| Enabling environment | 85.02 | 62.95 | 73.07 | 42.06 | 27.16 |

## Aggregation results

The same five countries under the two methods:

| Method | Switzerland | UAE | Spain | Egypt | Chad |
|---|---|---|---|---|---|
| Additive | 80.175 | 71.02 | 69.27 | 50.79 | 27.15 |
| Geometric | 130.42 | 111.89 | 108.81 | 74.68 | 37.19 |

## Main finding

On the 0-100 scale, Switzerland ranks first of the 133 countries, having come second the year before, and Chad last, despite gains in researchers in higher education and in employment through vocational education. Egypt scores 42.55 against a world average of 47.5. It ranks 90th of 133, and 24th of the 28 countries in the high human development group, and its score rose from 40.49 in 2022 to 42.55 in 2023, moving it up five places.

The report puts that climb down to education, women's participation in the labour force, the development of firms and the state's wider progress on knowledge. The United Arab Emirates is the highest-ranked Arab country at 26th of 133, on the strength of mobile upload and download speeds, educational attainment, the entrepreneurial employee activity rate and standard ICT skills.

Egypt's strongest pillar is pre-university education, at 64.75 and rank 80. Its weakest are research, development and innovation at 24.01, and higher education at 37.72 and rank 94. It ranks lowest of all on enabling environment, at 42.06 and rank 115. The index's country card lists its strengths as teachers in tertiary education and gender parity, market concentration, firms with products and services new to the market, state of cluster development, and citations per document. It lists the areas for improvement as female-to-male labour force participation, firms that spend on R&D, firms producing new products and services, the entrepreneurial employee activity rate, and academic freedom.

## Tools used

The one-page brief lists Power BI and Excel. Neither the report nor the presentation names the tools used, and no workbook or dashboard is included.

## How to run / reproduce

There is no code or workbook in this repository. To repeat the work: take the GKI 2023 scores for the 133 countries, apply the treatment steps above, rescale each variable to 0-100 with the min-max formula, weight the pillars 0.15 each and enabling environment 0.1, then aggregate additively and geometrically.

## Contents

- `README.md`: this file.
- `gki-banner.jpeg`: the banner above.
- `gki-report.pdf`: the written report, seven pages, covering the framework, the sub-indices, the construction steps and the results.
- `gki-slides.pdf`: the project presentation, 13 slides.
- `project-brief.pdf`: a one-page summary of the project.

## Notes

- The presentation and the report are the sources for everything above. The index data itself is not included; the work starts from the published GKI 2023 scores.
- The weights in the report's calculations add to 1.15, seven pillars at 0.15 plus enabling environment at 0.1, which is why the geometric results run above the 0-100 scale. Neither document comments on it.
- The presentation's aggregation slide prints Chad's additive result as 21.15; the report gives 27.15, which is what the weights and scores in both documents produce. The table above uses 27.15.
- No Power BI or Excel file is included, so the visuals cannot be rebuilt from this repository alone.

---

Hamsa Hani Elassal · [github.com/Hamsa-Elasaal](https://github.com/Hamsa-Elasaal)
