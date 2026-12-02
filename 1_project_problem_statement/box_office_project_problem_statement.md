# Project · Domestic Box Office Estimator for a Film Distributor

**Total marks:** 100 · **One deliverable:** a single completed Google Colab notebook (`.ipynb`)

---

## Scenario
You have joined the planning team of a film distributor that serves cinema chains in the style of BookMyShow and PVR. Before a film opens, the team must decide how many prints and screens to commit to in the **home market** (US and Canada). Nobody has built a way to answer the three open questions below.

1. **How much will a film earn at home?** Planners need an estimate of domestic earnings from details known **before** release: the budget, the release season, whether it is a sequel and whether it is rated R.
2. **Is the estimate better than guessing the average?** A model that cannot beat "always predict the average film" is not worth using.
3. **How wrong will it be?** A single number hides the risk. Planners need a prediction **with an honest range**, and a clear statement of what the estimate cannot tell them.

You answer all three in one connected notebook. The target is **domestic** earnings, estimated from budget, summer, holiday, sequel and rated R. Each Task uses only numbers computed in an earlier Task or in its own cells.

> The data is a public dataset of films, not data from any cinema chain or distributor. BookMyShow and PVR are only the setting for the decisions. Dollars are as recorded and are **not** adjusted for inflation.

---

## Submission guidelines (read first)
* Submit exactly **one file**: your completed notebook, with every cell run top to bottom and **all outputs visible**.
* **Textual deliverables only.** Your results are numbers printed by your code and sentences written by you. No screenshots, PDFs, slides, videos or audio are required or accepted.
* **No paid or account-gated service is needed.** Use Google Colab and the free libraries pandas, NumPy and scikit-learn. Reference numbers in this brief were verified on pandas 2.2.3 and 3.0.5 with scikit-learn 1.6.1 and 1.9.1; any recent version in that range is fine.
* Library documentation may be consulted. **The code, the numbers and the written answers must be your own.** Copied or near-identical written answers are reported to the programme.
* **Reproducibility is graded.** Your notebook must run top to bottom on a fresh Colab runtime using only `movies_project.csv`. Wherever this brief names a seed or a setting, use exactly that value.
* **Money** is in US dollars, in millions (`$M`). Write amounts as `$29.66M`.
* **Pass bands.** Numbers marked *exact* must match exactly. Numbers with a tolerance are results from the pinned configuration in this brief (the stated split, seed and column order). With the pinned settings a correct implementation stays inside the band. If a number is outside its band, check your code first.

### Notebook layout (use the starter notebook)
The starter notebook has, for each Task, instructions, an empty code cell, a **RESULTS cell** and the **Answer cells**. Keep this order. Do not rename the RESULTS keys. Fill the RESULTS values with numbers your own code computed; the printed output above the cell must show the same numbers.

---

## Provided data
| File | Rows | What it is |
|---|---|---|
| `movies_project.csv` | 3,201 | One row per film |

Columns of `movies_project.csv`:
| Column | Meaning |
|---|---|
| `Title` | Film title (1 missing) |
| `Release_Date` | Text such as `Jun 12 1998` |
| `Production_Budget` | Budget in US dollars (1 missing) |
| `US_Gross` | Domestic earnings in US dollars (7 missing, 66 equal to 0) |
| `MPAA_Rating` | `R`, `PG-13`, `PG`, `G`, `NC-17`, `Not Rated`, `Open`, or blank (605 blank) |

**Pinned definitions** (use exactly these):
```python
SEED = 42
FEATURES = ["budget_m", "summer", "holiday", "sequel", "rated_r"]
SEQUEL_PATTERN = r"\s(?:[2-6]|II|III|IV|V|VI)(?::.*)?$"   # str.contains(SEQUEL_PATTERN, regex=True)
```
* `budget_m` = `Production_Budget` / 1,000,000; `gross_m` = `US_Gross` / 1,000,000 (the target).
* `summer` = 1 when the release month is 5, 6 or 7; `holiday` = 1 when it is 11 or 12; otherwise 0.
* `sequel` = 1 when the title matches `SEQUEL_PATTERN`; otherwise 0.
* `rated_r` = 1 when `MPAA_Rating == "R"`; otherwise 0 (a missing rating gives 0).
* Budget bands for the typical miss: **under $20M**, **$20M to under $60M**, **$60M and over**.

---

## Task 1 · Prepare the films and set the baseline (25 marks)
Turns the raw file into a trustworthy table and sets the bar every model must beat. Tasks 2 to 4 use the split and the baseline you build here.

1. Read `movies_project.csv`. Drop films with a missing `Title`, `Production_Budget` or `US_Gross`.
2. Create `budget_m` and `gross_m`. Keep only films with `gross_m > 0` and `budget_m >= 1`.
3. Reset the index. Build `summer`, `holiday`, `sequel` and `rated_r` as defined above.
4. Split the features (in the order of `FEATURES`) and `gross_m` with `train_test_split(..., test_size=0.3, random_state=42)`.
5. The **baseline guess** is the average of `gross_m` in the **training** films. Use it as the prediction for every test film. Compute its MAE and R² on the test films.
6. Fill `results_1` and write **Answer 1.7 and 1.8** (two to three sentences): why the baseline is built from the training films, and what a model must do before we trust it.

**Reference numbers**
| Key in `results_1` | Reference | Tolerance |
|---|---|---|
| films_kept | 2,939 | exact |
| summer / holiday | 698 / 659 | exact |
| sequel / rated_r | 126 / 1,114 | exact |
| train_n / test_n | 2,057 / 882 | exact |
| baseline_guess_m | 48.43 | ±0.01 |
| baseline_mae_m | 41.07 | ±0.02 |
| baseline_r2 | −0.003 | ±0.002 |

## Task 2 · Fit the model and read it (25 marks)
Fits the regression and turns its numbers into sentences a planning team can use.

1. Fit `LinearRegression()` on the **training** films only, with the five features in the order of `FEATURES`.
2. Print the five coefficients and the intercept. Fill `results_2` (round to 2 decimals).
3. Write **Answer 2.4 and 2.5**: finish the sentence *"Each extra $1M of budget goes with about ... more domestic earnings, ..."* with your own number, and end it with what is being held constant.
4. Write **Answer 2.6**: read the `rated_r` coefficient in plain words, including what its sign says.
5. Write **Answer 2.7**: does a bigger budget cause bigger earnings? One or two sentences.
6. Write **Answer 2.8**: in your own words, how did the model learn these numbers from the training films?

**Reference numbers**
| Key in `results_2` | Reference | Tolerance |
|---|---|---|
| coef_budget_m | 0.96 | ±0.02 |
| coef_summer / coef_holiday | 18.75 / 12.97 | ±0.05 |
| coef_sequel / coef_rated_r | 34.60 / −12.87 | ±0.05 |
| intercept | 11.54 | ±0.05 |

## Task 3 · Test on films the model has never seen (25 marks)
Scores the model honestly and shows where it misses most.

1. Predict the **test** films. Count how many raw predictions are below 0, then **floor every prediction at 0**.
2. With the floored predictions, compute the test **MAE** and **R²**.
3. For each budget band, compute the **typical miss** (the average absolute miss of the test films in that band), rounded to 1 decimal.
4. Fill `results_3`. Write **Answer 3.4** (does the model beat the baseline, and by how many $M of average miss?), **Answer 3.6** (what do the three band numbers tell you?) and **Answer 3.7** (what does your R² mean in plain words?).

**Reference numbers**
| Key in `results_3` | Reference | Tolerance |
|---|---|---|
| negative_raw_predictions | 5 | exact |
| mae_m | 29.66 | ±0.05 |
| r2 | 0.403 | ±0.003 |
| band_miss_under_20 (415 films) | 18.9 | ±0.1 |
| band_miss_20_to_60 (321 films) | 28.9 | ±0.1 |
| band_miss_60_plus (146 films) | 61.9 | ±0.1 |

## Task 4 · Build the estimator and name its limits (25 marks)
Packages the model so a planner can use it, with an honest range and a stated limit.

1. Write `domestic_estimate(budget_m, summer, holiday, sequel, rated_r)` that returns `(prediction, low, high)`:
   * the prediction is the model's prediction for one film, **floored at 0**;
   * `low` and `high` are the prediction minus and plus the typical miss of **that film's budget band from Task 3** (`low` floored at 0);
   * it prints one readable line, for example `Estimate $32M (typical range $3M to $61M)`.
2. Run it on these three films the model never saw, and read their real earnings from the table:

| Film | budget_m | summer | holiday | sequel | rated_r |
|---|---|---|---|---|---|
| Knock Off | 35 | 0 | 0 | 0 | 1 |
| End of Days | 100 | 0 | 1 | 0 | 1 |
| The Hangover | 35 | 1 | 0 | 0 | 1 |

3. Fill `results_4` (whole-number estimate and range, real earnings to 1 decimal).
4. Write **Answer 4.5** (which real earnings fall inside their range and which do not), **Answer 4.6** (one thing this estimator cannot tell a distributor) and **Answer 4.7** (back that limit with one number from your own output).

**Reference numbers**
| Film | estimate_m | low_m to high_m | real_m | Tolerance |
|---|---|---|---|---|
| Knock Off | 32 | 3 to 61 | 10.3 | ±1 on estimate and range |
| End of Days | 107 | 45 to 169 | 66.9 | ±1 on estimate and range |
| The Hangover | 51 | 22 to 80 | 277.3 | ±1 on estimate and range |

---

## Marks
| Task | Marks |
|---|---|
| 1 · Prepare the films and set the baseline | 25 |
| 2 · Fit the model and read it | 25 |
| 3 · Test on films the model has never seen | 25 |
| 4 · Build the estimator and name its limits | 25 |
| **Total** | **100** |

Each task is graded line by line on three things: numbers that match the reference and your own output; written answers that explain the idea correctly in your own words; and consistency between your code, your numbers and your written answers. A line is awarded in full or not at all.

## Submission
Submit one file: your completed notebook, run top to bottom, with all outputs visible and every RESULTS cell and Answer cell filled. It must contain: Task 1 to 4 code, the four RESULTS cells, and the written answers 1.7 and 1.8, 2.4 and 2.5, 2.6, 2.7, 2.8, 3.4, 3.6, 3.7, 4.5, 4.6 and 4.7.
