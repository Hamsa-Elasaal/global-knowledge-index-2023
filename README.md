![Global Knowledge Index 2023](gki-banner.png)

# Global Knowledge Index 2023

How do 133 countries rank on the seven knowledge pillars, and where does Egypt sit?

## The question

How do the 133 countries in the Global Knowledge Index 2023 score across its seven pillars, and where does Egypt fall on each one?

## The data

The Global Knowledge Index 2023, published by the Mohammed bin Rashid Al Maktoum Knowledge Foundation with UNDP: 133 countries scored on seven pillars. The index data is not included in this repository; the work starts from the published scores.

## The method

The presentation walks through how the index is built, in five steps.

**1. Preliminary data treatment.** Variables whose skewness and kurtosis fall outside the desired range go through Winsorization first. Where that is not sufficient, a logarithmic transformation or a second/third power; where that is still not sufficient, a logarithmic median and normalisation.

**2. Normalisation.** Variables with a positive relationship are rescaled to 0-100:

    normalised value = (country value - minimum sample value) / (maximum sample value - minimum sample value) x 100

Variables with an inverse relationship use the flipped form, subtracting the country value from the maximum instead.

**3. Weighting.** Every pillar carries the same weight except the enabling environment indicator.

**4. Aggregation.** Two methods are compared: the additive method, summing each pillar value times its weight, and the geometric method, multiplying the weighted powers of the pillar values.

**5. Uncertainty.** The presentation states there is none, because there is no missing data and nothing that would cause a difference.

## Normalised scores

Five countries on the index and on each of its seven pillars, as the presentation reports them:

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

The same five countries under the two aggregation methods, as the presentation reports them:

| Method | Switzerland | UAE | Spain | Egypt | Chad |
|---|---|---|---|---|---|
| Additive | 80.175 | 71.02 | 69.27 | 50.79 | 21.15 |
| Geometric | 130.42 | 111.89 | 108.81 | 74.68 | 37.19 |

## Main finding

On the 0-100 scale, Switzerland ranks first of the 133 countries and Chad last. Egypt scores 42.55 (rounded to 42.5 on the index's country card) against a world average of 47.5. It ranks 90th of 133, and 24th of the 28 countries in the high human development group, and its score rose from 40.49 in 2022 to 42.55 in 2023, moving it up five places over the two years.

Egypt's strongest pillar is pre-university education, at 64.75 and rank 80. Its weakest are research, development and innovation at 24.01, and higher education at 37.72 and rank 94. It ranks lowest of all on enabling environment, at 42.06 and rank 115. The index's country card lists its strengths as teachers in tertiary education and gender parity, market concentration, firms with products and services new to the market, state of cluster development, and citations per document. It lists the areas for improvement as female-to-male labour force participation, firms that spend on R&D, firms producing new products and services, the entrepreneurial employee activity rate, and academic freedom.

## Tools used

The one-page brief lists Power BI and Excel. The presentation does not name the tools used, and no workbook or dashboard is included.

## How to run / reproduce

There is no code or workbook in this repository. To repeat the work: take the GKI 2023 scores for the 133 countries, apply the treatment steps above, rescale each variable to 0-100 with the min-max formula, weight the pillars equally apart from enabling environment, then aggregate additively and geometrically.

## Contents

- `README.md`: this file.
- `gki-banner.png`: the banner above.
- `project-brief.pdf`: a one-page summary of the project.
- `gki-slides.pdf`: the project presentation, 13 slides.

## Notes

- The presentation is the source for everything above; it is in this repository as `gki-slides.pdf`.
- The index data itself is not included. The presentation works from the published GKI 2023 scores.
- The geometric aggregation values on the presentation's slide run above 100, while the index itself is on a 0-100 scale. The presentation does not reconcile the two, and neither does this README.
- No Power BI or Excel file is included, so the visuals cannot be rebuilt from this repository alone.

---

Hamsa Hani Elassal · [github.com/Hamsa-Elasaal](https://github.com/Hamsa-Elasaal)
