Comparative Phytochemical Analysis of Fresh and Dried Ginger (Zingiber officinale)

Project Overview

This project uses Python to analyse and compare the phytochemical composition of fresh and dried ginger (Zingiber officinale) samples collected from selected markets in Bwari Area Council, FCT Abuja, Nigeria.

The analysis focuses on five phytochemical groups: total phenolics, flavonoids, tannins, saponins, and alkaloids.

The project applies data analysis and statistical techniques to investigate differences in phytochemical content between fresh and dried ginger samples.

Research Objectives

- Compare the phytochemical content of fresh and dried ginger samples.
- Organise and analyse experimental data using Python.
- Calculate descriptive statistics for each phytochemical group.
- Apply independent-samples Welch's t-tests to assess differences between fresh and dried samples.
- Interpret the statistical findings in relation to the research objectives.

Dataset

The dataset contains 16 sample-level records collected from four markets:

- Dutse Alhaji
- Ushafa
- Dutse Village
- Bwari

The samples comprise:

- 8 fresh ginger samples
- 8 dried ginger samples

Five phytochemical datasets were analysed separately.

Tools and Technologies

- Python – programming language
- Google Colab – development environment
- Pandas – data organisation and analysis
- NumPy – numerical operations
- Matplotlib – data visualisation library
- SciPy – statistical analysis

Methods

The analysis involved:

1. Importing the required Python libraries.
2. Creating and organising the experimental datasets using Pandas DataFrames.
3. Classifying samples into fresh and dried groups.
4. Calculating descriptive statistics, including sample count, mean, standard deviation, minimum and maximum.
5. Performing Welch's independent-samples t-tests to compare fresh and dried samples.
6. Interpreting p-values using a significance threshold of 0.05.
7. Exporting the processed datasets and final results as CSV files.

Key Findings

The analysis revealed that:

- Total phenolic content: Dried ginger had a higher mean content (2,890.24 mg GAE/g) than fresh ginger (1,655.37 mg GAE/g). The difference was statistically significant (p = 0.0402).
- Flavonoid content: No statistically significant difference was observed (p = 0.7402).
- Tannin content: No statistically significant difference was observed (p = 0.5871).
- Saponin content: No statistically significant difference was observed (p = 0.2594).
- Alkaloid content: No statistically significant difference was observed (p = 0.2598).

Overall, only total phenolic content showed a statistically significant difference between fresh and dried ginger samples at the 0.05 significance level.

Project Files

- "Ginger_Phytochemical_Data_Analysis.ipynb" – Python notebook containing the analysis.
- "ginger_final_results.csv" – final comparative results.
- "ginger_phenolic_data.csv" – phenolic dataset.
- "ginger_flavonoid_data.csv" – flavonoid dataset.
- "ginger_tannin_data.csv" – tannin dataset.
- "ginger_saponin_data.csv" – saponin dataset.
- "ginger_alkaloid_data.csv" – alkaloid dataset.

Limitations and Data Considerations

- The analysis contains 16 sample-level records, with eight samples in each condition.
- The findings should be interpreted cautiously because of the relatively small sample size.
- Some inconsistencies were identified between individual thesis tables and their accompanying narrative descriptions. Table-based values and documented corrections were used in preparing the datasets.
- The GC-MS comparison involved only one fresh and one dried sample due to resource constraints; it was not included in the five-group statistical testing.

Conclusion

This project demonstrates the application of Python programming and statistical analysis to experimental biotechnology data. It provided an opportunity to work with real research results, organise datasets, conduct statistical comparisons, and interpret findings scientifically.

It also represents an intersection of biotechnology and data science, with practical applications in phytochemical research and biological data analysis.

Author

Akpah Ojochegbe Dorothy

BSc Biotechnology

Research Area: Biotechnology | Phytochemical Analysis | Python Data Analysis




