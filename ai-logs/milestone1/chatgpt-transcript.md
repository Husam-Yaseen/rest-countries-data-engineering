## Post-implementation review 
My teammate and I are starting a Data Engineering project for one of our university courses. We've attached screenshots containing the project description and our instructor's guidelines.

Could you go through the attached instructions and give us a short overview of the project's main objective? We'd also like you to identify the specific tasks, requirements, and expected deliverables for Milestone 1.

Please help us develop an organized, step-by-step approach to completing this milestone while ensuring that our work aligns with the overall project and prepares us for the next phase.

For now, we'd prefer to concentrate only on Milestone 1. If any information in the screenshots is missing or unclear, please point it out so we can provide further clarification.

Please provide your response in English

### ChatGPT

## Project objective

Your team will build a data engineering pipeline that turns real-world country data from the REST Countries API into a dataset you can analyze and later use for modeling and an interactive dashboard. **Milestone 1 is about producing a trustworthy dataset and showing how you built it.** It is worth **15 points**.

## Milestone 1 step-by-step plan

| Step | What to do | What to produce |
|---|---|---|
| 1. Set up the project | Create the required **public GitHub repository**. Start an AI usage log now so both teammates can record assistance as you work. | A shared repository and an `/ai-logs/milestone1/` folder. |
| 2. Extract and flatten | Retrieve **all countries** from the REST Countries API and save the original response before transforming it. Convert nested fields, including **languages, currencies, and borders**, into a usable table. A practical design is one row per country with its ISO code retained. | The raw dataset, extraction code, and a table ready for profiling. |
| 3. Profile before cleaning | Inspect the raw values in the table. Report column types, missing values, potential outliers, and summary statistics. Include concrete results such as missing-value counts, population and area distributions, and country counts by region. | A profile that identifies which fields need attention and why. |
| 4. Clean reproducibly | Use a documented script to handle missing or inconsistent values. Decide when to drop, impute, or flag a value and explain each choice. For example, check whether an empty borders field means a country has no land neighbors before treating it as missing. | The cleaned dataset, cleaning code, and a record of decisions and justifications. |
| 5. Answer at least five questions visually | Choose questions your team can answer from the data. Give each chart a clear title, labels, units where applicable, and a short explanation of what it shows. | **At least five exploratory visualizations**, each with a written finding. |
| 6. Verify and submit | Have one teammate rerun the other’s work from the saved raw data. Confirm that the code recreates the cleaned output without manual edits. Assemble the profiling report and check the submission list below. | A reproducible pipeline, a PDF report, and the repository link for e-learning. |

**Enrichment is optional.** If you choose to add a second dataset, the instructions allow you to match it by country name or ISO code. Keeping the ISO code and documenting what each column means will also make the cleaned data easier to reuse in Milestone 2.

### Five possible chart questions

1. How many countries are in each region?
2. How does the distribution of country populations vary by region?
3. Which ten countries have the largest land area?
4. How does the number of listed languages per country vary across regions?
5. What relationship, if any, appears between a country’s area and its population?

For each chart, write the finding **after** plotting the data. For example, a regional population box plot can show which region has the highest median or the widest spread. Report what your chart actually shows.

## Submission checklist

**Deadline shown in the screenshot: Saturday, 28 November 2026 at 11:59 PM.**

- **Public GitHub repository** containing the raw dataset, cleaned dataset, and extraction and cleaning code. Share the repository link on e-learning.
- **Profiling report in PDF format** covering data types, summary statistics, missingness and outlier findings, cleaning decisions and their justification, and all five or more charts with explanations.
- **AI usage disclosure.** Since you used AI for planning, save this conversation under `/ai-logs/milestone1/`. Include a short index listing the tool name, version, and what each transcript covers. The instructions say the transcript itself is assessed.

The **15-point technical rubric** assigns **3 points** to extraction and flattening, **5** to profiling and cleaning, **4** to visualizations, and **3** to documentation and reproducibility. Profiling and cleaning carry the most weight, so connect each important cleaning decision to a finding from your raw-data profile.

The screenshot is readable. Two implementation details are unspecified: the exact API endpoint or version and the required dataset file formats. If your instructor supplied those elsewhere on e-learning, follow them. Otherwise, raw JSON and a cleaned CSV are practical choices.


We used REST Countries v5 and saved the raw response as JSON and the cleaned table as CSV. In our flattening step, both a missing borders field and an empty borders list become a blank CSV cell. What can we actually conclude from the 86 blank border cells, and how could we check our interpretation against the raw JSON?


### ChatGPT

The 86 blanks tell you that **86 rows have no border code recorded in the flattened CSV**. They don’t tell you how many of those countries have no land borders. Your flattening step gave two different inputs the same output: an empty list (`"borders": []`) and an absent `borders` field.

To check, take the country codes from those 86 rows and match each one to its raw JSON record. For each match, test whether the key exists **before** reading its value. Using `record.get("borders", [])` would repeat the original problem because it returns `[]` when the key is absent.

| What you find in the raw record | What you can conclude |
|---|---|
| `"borders": []` | The API explicitly returned an empty list. No land neighbors were listed for that country. |
| No `borders` key | The response omitted the field. Its omission alone doesn’t establish whether the country has land neighbors. |
| `"borders": null` | The field was present without a value. Count this separately if it occurs. |
| A nonempty `borders` list | The raw record contains border codes. Check the country-code match and the flattening step to see why the CSV cell is blank. |

Count the rows in each category and record any unmatched country codes. Together, the counts should add up to **86**. For your report, a precise finding would be: “Of the 86 blank CSV cells, *X* came from explicit empty lists and *Y* from omitted fields.” Include any other categories you actually find. If you later calculate the number of bordering countries, use zero for an explicit empty list and keep an omitted field as unknown unless you verify what omission means.

I’m reviewing our results and have one question about outliers. The IQR rule flagged 30 population values, and we kept them in the dataset. How can we tell whether a flagged value is a data error or simply a country with a very large population?

### ChatGPT

An IQR flag tells you a population is unusually far from the middle of your dataset. Country populations vary widely, so even a correctly recorded population can cross that threshold.

For each of the 30 flagged values, check three things:

1. **Country and year.** Match the CSV row to the raw JSON by country code. Confirm the population value survived extraction and cleaning correctly.
2. **Independent estimate.** Compare the value with a UN or World Bank population estimate for the same country and reference year, if available. Look for agreement in scale. Small differences can arise from different estimation methods.
3. **Signs of an error.** Investigate large discrepancies. For example, a value close to **1,000 times** the reference estimate suggests checking whether one source reports people and the other reports thousands.

Keeping the 30 rows while you review them is reasonable. If all you’ve checked so far is the IQR result, your report can say: **“The IQR rule flagged 30 population values. We retained them because an extreme value alone was insufficient evidence of a data error.”**

##  Code review after implementation

My teammate and I have written our Milestone 1 Python pipeline. Could you review the attached scripts and answer these questions
1. In extract.py, how does the pagination loop fetch all the records, and what makes it stop?
2. In flatten.py, how do we turn nested fields such as languages, currencies, and borders into CSV columns?
3. In inspectdata.py and clean.py, which issues do we detect, which values do we change, and why do we flag missing country codes while keeping those rows?
4. In charts.py, where exactly do we filter out zero populations, and which charts are affected?
Please point to the relevant lines, explain what they do, and flag any issue you see. I want to understand and explain our implementation. Please leave the code as written

https://github.com/Husam-Yaseen/rest-countries-data-engineering

### ChatGPT


I reviewed all five scripts at [commit `e63980b`](https://github.com/Husam-Yaseen/rest-countries-data-engineering/tree/e63980b927ca909a6e9683fe807ba2719976d3aa) and checked the committed JSON and CSV. **Both datasets contain 254 records.** The four records with missing country codes and the two with zero population are all present in the cleaned CSV. Only two charts explicitly filter on population.

### 1. How `extract.py` fetches every page

The loop starts at `offset = 0` and requests up to 100 records. After each response, it reads `data["objects"]` and appends those records to `countries`. **The normal stop condition is `data["meta"]["more"]` becoming false.** The script appends the final page *before* checking that flag, so it keeps the last batch even when it contains fewer than 100 records. [extract.py, lines 7–30](https://github.com/Husam-Yaseen/rest-countries-data-engineering/blob/e63980b927ca909a6e9683fe807ba2719976d3aa/extract.py#L7-L30)

If more records remain, `offset += len(page)` advances by the number actually received. If the API says more records remain but returns an empty page, the script raises an error because the offset cannot advance. **One limitation:** the script prints the downloaded and expected totals but never checks that they match. It then saves the combined list of country objects as JSON. [extract.py, lines 29–45](https://github.com/Husam-Yaseen/rest-countries-data-engineering/blob/e63980b927ca909a6e9683fe807ba2719976d3aa/extract.py#L29-L45)

### 2. How `flatten.py` turns nested fields into columns

The script writes one CSV row per country. Lines 18–22 select individual values such as the common name, alpha-3 code, and area. Lines 23–25 handle fields that can contain several values. [flatten.py, lines 11–26](https://github.com/Husam-Yaseen/rest-countries-data-engineering/blob/e63980b927ca909a6e9683fe807ba2719976d3aa/flatten.py#L11-L26)

| CSV column | Line | What goes into one cell |
|---|---:|---|
| `languages` | 23 | The `name` from each language object, joined with ` \| `. |
| `currencies` | 24 | The `code` from each currency object, joined with the same separator. |
| `borders` | 25 | The border codes joined directly, because the list already contains strings. |

The `or []` fallback makes an absent field, a `null`, and an empty list all produce a blank cell. **For your actual snapshot, all 86 blank border cells came from explicit empty lists.** Every raw record had a `borders` field, and the other 168 had populated lists. You can therefore say, “The API listed no land neighbors for 86 records.” [Raw JSON](https://github.com/Husam-Yaseen/rest-countries-data-engineering/blob/e63980b927ca909a6e9683fe807ba2719976d3aa/countries_raw.json)

### 3. What `inspectdata.py` detects and what `clean.py` changes

| Lines | Actual behavior |
|---|---|
| [inspectdata.py, 8–17](https://github.com/Husam-Yaseen/rest-countries-data-engineering/blob/e63980b927ca909a6e9683fe807ba2719976d3aa/inspectdata.py#L8-L17) | Counts rows and blank cells in every column. Checks repeated **nonblank** codes after trimming whitespace. The comparison is case-sensitive, so `abc` and `ABC` would pass this check even though cleaning would make them identical. |
| [inspectdata.py, 21–46](https://github.com/Husam-Yaseen/rest-countries-data-engineering/blob/e63980b927ca909a6e9683fe807ba2719976d3aa/inspectdata.py#L21-L46) | Checks whether population and area can be read as finite, nonnegative numbers. Zero is valid here. For valid values, it prints the minimum, median, maximum, and the count outside the 1.5 × IQR bounds. Your 30 population outliers are a **reported count**. The script does not attach an outlier flag to individual rows. |
| [clean.py, 8–18](https://github.com/Husam-Yaseen/rest-countries-data-engineering/blob/e63980b927ca909a6e9683fe807ba2719976d3aa/clean.py#L8-L18) | Strips leading and trailing whitespace from every cell, uppercases the country code, and adds `code_missing` as `yes` or `no`. Line 16 writes every row. Population and area receive only whitespace trimming, so zeros and outliers are retained. |

**Why keep rows with missing codes?** A missing code affects operations that need that identifier, such as joining another dataset by ISO code. The row can still contribute to a regional count or a population chart. The flag lets you identify those rows before a join while preserving their other data. In your CSV, the four flagged records are Abkhazia, Northern Cyprus, Somaliland, and South Ossetia. [Cleaned CSV](https://github.com/Husam-Yaseen/rest-countries-data-engineering/blob/e63980b927ca909a6e9683fe807ba2719976d3aa/countries_clean.csv)

### 4. Exactly where `charts.py` excludes zero populations

| Chart | Population filter | What happens |
|---|---|---|
| Records by region | None | Counts every row, including both zero-population records. [Lines 6–16](https://github.com/Husam-Yaseen/rest-countries-data-engineering/blob/e63980b927ca909a6e9683fe807ba2719976d3aa/charts.py#L6-L16) |
| Top 10 by population | None | Sorts all rows by population and takes the first ten. The two zeros fall outside the top ten through ranking. [Lines 18–31](https://github.com/Husam-Yaseen/rest-countries-data-engineering/blob/e63980b927ca909a6e9683fe807ba2719976d3aa/charts.py#L18-L31) |
| Area distribution | None | Line 36 checks **area > 0** before taking `log10(area)`. Population plays no role. [Lines 35–44](https://github.com/Husam-Yaseen/rest-countries-data-engineering/blob/e63980b927ca909a6e9683fe807ba2719976d3aa/charts.py#L35-L44) |
| Area vs. population scatter plot | **Line 50** | Keeps a point only if **both** area and population are positive, because both axes use logarithmic scales. [Lines 46–65](https://github.com/Husam-Yaseen/rest-countries-data-engineering/blob/e63980b927ca909a6e9683fe807ba2719976d3aa/charts.py#L46-L65) |
| Population by region box plot | **Line 70** | Adds only positive populations to each region’s group. The population axis uses a logarithmic scale. [Lines 66–83](https://github.com/Husam-Yaseen/rest-countries-data-engineering/blob/e63980b927ca909a6e9683fe807ba2719976d3aa/charts.py#L66-L83) |

In this snapshot, **Bouvet Island** and **Heard Island and McDonald Islands** have zero population, and every record has positive area. The scatter plot and box plot therefore each use **252 of 254 records**. One detail worth mentioning when presenting the results is that the regional box plots summarize **positive-population records**. Including zeros would change the input to those regional statistics. [Cleaned CSV](https://github.com/Husam-Yaseen/rest-countries-data-engineering/blob/e63980b927ca909a6e9683fe807ba2719976d3aa/countries_clean.csv)
