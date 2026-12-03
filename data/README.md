## Data

All files are from the [World Happiness Report data page](https://worldhappiness.report/data-sharing/).

| File | What's in it |
|---|---|
| `WHR26_Data_Figure_2.1.xlsx` | Every happiness ranking the WHR has published since 2011, with each country's score, rank and margin of error. |
| `DataForTable2.1.xls` | Yearly scores for each country from 2005 to 2023, plus the six factors the WHR uses to explain them (income, social support, life expectancy, freedom, generosity, corruption). The WHR no longer hosts it, so this is an [archived copy](https://web.archive.org/web/20241202221257/https://happiness-report.s3.amazonaws.com/2024/DataForTable2.1.xls). |
| `WHR20_Data_Figure_2.1.xls`, `WHR21_Data_Figure_2.1.xls` | The 2020 and 2021 rankings. I only use them for the region each country belongs to. |
| `WHR20_Data_Figure_2.4.xls` | How much each country's score changed between 2008–12 and 2017–19, before COVID. |
| `WHR21_Data_Mortality.xlsx` | COVID deaths per country in 2020 and how much people trust their institutions. |

Not used: the `WHR22`–`WHR25` Figure 2.1 files, because the WHR26 file already includes their rankings, and `WHR20_Statistical_Appendix_02.xlsx`.

`clean/` holds the tidy tables made by `data_analysis/01_cleaning.ipynb`. Use those instead of the raw files.
