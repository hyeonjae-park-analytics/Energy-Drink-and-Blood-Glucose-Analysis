# Energy Drink and Blood Glucose Analysis

**UCLA · STATS 101B · R / Quarto · Randomized experiment**

A statistical analysis of whether caffeinated and caffeine-free energy drinks produce different short-term changes in blood glucose among simulated adults aged 20–39 on the Islanders platform.

[Full project report (PDF)](Final_Project_Report.pdf) · [R analysis (Quarto)](Final_Project_Report.qmd) · [Analysis dataset (CSV)](caffeine_glucose_FINAL_RAW.csv)

## Key Findings

| Metric | Result |
|---|---:|
| Primary sample | 42 simulated participants (21 per group) |
| Mean glucose change — caffeinated | 31.43 mg/dL |
| Mean glucose change — caffeine-free | 33.81 mg/dL |
| Mean difference (caffeinated − caffeine-free) | −2.38 mg/dL |
| 95% confidence interval | −6.14 to 1.38 mg/dL |
| Welch two-sample t-test | t = −1.281; df = 38.933 |
| Two-sided p-value | 0.208 |

The estimated mean change was lower in the caffeinated group, but the difference was not statistically significant at the 0.05 level. The confidence interval includes zero; the study does not establish that the treatments are equivalent.

![Glucose change by treatment and estimated mean difference with 95% confidence interval](visualizations/glucose_change.png)

*Supplemental portfolio figure generated from the shared data using Python; the original statistical analysis is in the R/Quarto report.*

## Research Question and Experimental Design

Does consuming a 250 mL caffeinated energy drink, rather than a 250 mL caffeine-free energy drink, change the short-term mean blood glucose response?

- **Design:** Completely randomized, two independent treatment groups; no blocking or blinding.
- **Population:** Eligible, consenting simulated Arcadia residents aged 20–39.
- **Outcome:** Post-treatment glucose minus baseline glucose (mg/dL), measured 9–11 minutes after treatment.
- **Sample:** 42 primary assignments and four prespecified reserve assignments; reserves were not used.
- **Analysis:** Two-sided Welch two-sample t-test, with a 95% confidence interval and significance level of 0.05.

## Data Preparation and Validation

1. Imported and audited 46 assignment records.
2. Selected the 42 primary records with usable responses.
3. Verified 21 observations per group and no missing primary outcomes.
4. Checked the response definition, descriptive statistics and distributional assumptions.
5. Estimated the treatment contrast and interpreted uncertainty.

The CSV provided here is a minimized public-facing copy of the original simulation dataset. It retains the fields required for the analysis, including the assignment status, treatment, glucose measurements, elapsed time and response usability. Participant identifiers, names, household identifiers, team-member names, and nonessential fields have been omitted; sex labels have been standardized. All 46 assignment records are retained, including the unused reserves. The original column count in the report may therefore differ from the shared CSV.

## Individual Contribution

This repository presents my individual statistical report from a collaborative UCLA course experiment. My contributions included collecting simulated experimental observations, preparing and checking the analysis dataset, conducting the R-based statistical analysis, interpreting the results, and documenting the methodology and findings.

## Reproduce the Analysis

**Requirements:** R, Quarto, and the R package `knitr`. A LaTeX installation is needed to render the PDF.

1. Download or clone this repository.
2. Keep the CSV in the same folder as the Quarto source.
3. In R, install the required package if needed:

   ```r
   install.packages("knitr")
   ```

4. From the repository directory, render the report:

   ```bash
   quarto render Final_Project_Report.qmd
   ```

The report contains the data audit, descriptive statistics, boxplots, Welch t-test, and Q-Q diagnostics.

## Limitations

- This was a simulation study, not a clinical study involving real people.
- The small sample limits precision; recruitment was not a simple random sample of the broader simulated population.
- Only one drink volume and a short measurement window were investigated.
- No blinding was used.
- Confirmatory data collection extended beyond the registered end date, while the treatment allocation, response definition, measurement window and primary analysis were unchanged.

## Tools and Skills

**R · Quarto · Data cleaning and validation · Experimental design · Exploratory data analysis · Data visualization · Welch t-test · Confidence intervals · Statistical communication**
