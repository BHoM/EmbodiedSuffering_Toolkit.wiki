---
panflute-filters: [div-table]
panflute-path: 'panflute/docs/source'
---

::::: {.divtable}
:::: {.tcaption}
a caption here (optional), only the first paragraph is used.
::::
:::: {.thead}
[Header 1]{width=0.4 align=center}
[Header 2]{width=0.6 align=default}
::::
:::: {.trow}
::: {.tcell}

1. any
2. normal markdown
3. can go in a cell

:::
::: {.tcell}
![](https://pixabay.com/get/e832b60e2cf7043ed1584d05fb0938c9bd22ffd41cb2144894f9c57aae/bird-1771435_1280.png?attachment){width=50%}

some text
:::
::::
:::: {.trow bypara=true}
If bypara=true

Then each paragraph will be treated as a separate column
::::
any text outside a div will be ignored
:::::

| Limitation Category | Limitation Details | Temporal Information | Databases | Sources |
| --- | --- | --- | --- | --- |
| U.S. Import Data | 1. Material selection decisions were at the discretion of what the selectors deem ‘building enclosure’ materials. The decisions were based on the selectors’ AEC experience and on their familiarity of the core materials measured in carbon capture engines. <br> <br> 2. Since U.S. import data categories were the first datasets collected, those categories determine the total list of materials included in the study. <br> <br> 3. The material weight is measured by “Vessel Self-Weight” instead of by weight of the material, as recommended by a supply chain specialist. <br> <br> 4. Methodology: The methodology for each import and export calculation is described in a chart located on each Import Data spreadsheet. | Ask | https://usatrade.census.gov/index.php?do=login | Sources are listed in the methodology chart located on each Import Data spreadsheet. |
| ITUC Data | 1. ITUC-evaluated countries are scored on a scale of 1-5+. We normalized the ITUC scale in our dataset to become a scale 1-6. This normalization will result in some inaccuracies, since the difference between a 5-scored country and a 5+ scored country may be much more drastic than the difference between a 3-scored country and a 4-scored country. | Ask | ITUC Global Rights Index 2021 | chrome-extension://efaidnbmnnnibpcajpcglclefindmkaj/https://files.mutualcdn.com/ituc/files/ITUC_GlobalRightsIndex_2021_EN-final.pdf |
| Labor exploitation Data | 1. We are evaluating all territories and countries listed in any input dataset, e.g. Import Datasets. Since new datasets therefore a new list of countries will be input all of the time, a number of existing territories or countries will not be analyzed per whole-building-analysis, depending on the Input data | Ask | Forthcoming | Forthcoming 
| Global Slavery Index | 1. GSI 2018: GSI 2018 was created first through Gallop World Poll surveys, and then estimates based on those surveys. 2014 and 2016 surveys across 48 countries, all of which had cases of modern slavery, were conducted. Then, the prevalence/number of people in modern slavery at any given point between 2012 and 2016 was estimated based on those surveys. So, GSI 2018 refers to the estimated prevalence/number of people in modern slavery at any point between 2012 - 2016, and it is informed by 2014 and 2016 surveys across 48 countries. <br> <br> 2. GSI 2016: The estimates in GSI 2016 are informed by surveys in 25 countries conducted in 2014 and 2015. These surveys were also utilized in GSI 2018 and ask about experiences of modern slavery that occurred in the preceding five year. <br> <br> 3. GSIs 2013 and 2014 were informed by the estimates taken from surveys collected in 2014. <br> <br> *Note: these estimates are not comparable across editions (e.g. GSI 2016 to GSI 2018) due to the significant changes to the methodology.* | Ask | GSI 2018 | Forthcoming |

| Limitation Category | Limitation Details |
| --- | --- |
| Commodity data-gathering methodology | 1. Methodology creates inconsistency between both commodity data sources and data source years. <br> <br> > Methodology : <br> <br> >> 1.i. Pulled import data from U.S.C.B. <br> <br> >> 1.ii. On U.S.G.S., found U.S. Export and Domestic Production data to match 10/13 Import data sets, but with differing years than that >>>>> of import data <br> <br> >> 1.iii. Decided instead to pull all import and export data from the same source,  U.S.C.B., and pull all available U.S. domestic production >>>>> data (10 out of 13 sets) from U.S.G.S. The remaining 3 U.S. domestic production datasets were pulled from various sources. <br> <br> >> 1.iv. Finally, when deciding what year of data to pull, we matched the years of most-recently available U.S. domestic production and >>>>> U.S. export data and left all U.S. import data at the year of 2021. U.S. import and export can be produced for any year. <br> <br>2. Since U.S. import data categories were the first datasets collected, those categories determine the total list of commodities included in the study.|
| U.S. Import Data | Show file differences that haven't been staged |
| ITUC Data | List all new or modified files |
| Current data vs. old data | Show file differences that haven't been staged |

| Limitation Category | Limitation Details |
| --- | --- |
| Commodity data-gathering methodology | <ul><li>Pulled import data from U.S.C.B. (1)</li><li>On U.S.G.S., found U.S. Export and Domestic Production data to match 10/13 Import data sets, but with differing years than that of import data (2)</li></ul>|
| U.S. Import Data | Show file differences that haven't been staged |
| ITUC Data | List all new or modified files |
| Current data vs. old data | Show file differences that haven't been staged |

| Limitation Category | Limitation Details |
| --- | --- |
| Commodity data-gathering methodology | Methodology creates inconsistency between both commodity data sources and data source years. Methodology: (1) pulled import data from U.S.C.B. (2) On U.S.G.S., found U.S. Export and Domestic Production data to match 10/13 Import data sets, but with differing years than that of import data. (3) |
| U.S. Import Data | Show file differences that haven't been staged |
| ITUC Data | List all new or modified files |
| Current data vs. old data | Show file differences that haven't been staged |



| Limitation Category | Limitation Details |
| --- | --- |
| Commodity data-gathering methodology | Methodology creates inconsistency between both commodity data sources and data source years. 
> Method: |
| U.S. Import Data | Show file differences that haven't been staged |
| ITUC Data | List all new or modified files |
| Current data vs. old data | Show file differences that haven't been staged |

## Limitation Details
### > 1. Commodity data-gathering methodology
Methodology creates inconsistency between both commodity data sources and data source years. Method:

How to edit a table: https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-tables
