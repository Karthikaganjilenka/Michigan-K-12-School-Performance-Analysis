# Michigan K–12 School Performance Analysis

> Can data tell us why some schools succeed while others struggle? We went looking for answers.

Michigan publishes standardized test data for every public school every year — thousands of rows of numbers that most people never look at. We looked. Using five years of real data (2018–2024), we explored what actually drives school performance, tested hypotheses, and built a machine learning model to predict whether a school will meet the SAT benchmark.

---

## Objectives

- Clean and process 10,000+ rows of messy public education data
- Explore trends across school types, attendance, gender, staffing, and COVID impact
- Test 6 data-driven hypotheses through visualization and statistical analysis
- Build a **Random Forest classifier** to predict SAT benchmark attainment (97% accuracy)

---

## Project Structure

```
CIS635_Project/
├── CIS635_Project.ipynb         # Full analysis: cleaning → EDA → modeling
├── CIS635_Project_report.pdf    # Written report
├── KDD_Presentation.pptx        # Class presentation
└── data.xlsx                    # Source: MI School Data Portal
```

---

## Dataset

**Source:** [MI School Data Portal](https://www.mischooldata.org/) — 10,422 rows × 15 columns after cleaning, covering Michigan public schools from 2018–19 to 2023–24.

Key attributes: attendance rate, chronic absenteeism, M-STEP subject scores (ELA, Math, Science, Social Studies), SAT benchmark %, teacher FTE, student count, and school entity type (LEA / PSA / ISD).

---

## Data Preprocessing

The raw data had suppressed values (`<5%`, `>95%`, `*`), metadata rows, and inconsistent types. We applied midpoint imputation for suppressed values, dropped rows missing critical fields, standardized column names, and engineered a `Student_Teacher_Ratio` feature.

---

## Key Findings

| Hypothesis | Finding |
|---|---|
| Does school type affect staffing? | Yes — LEA districts have the highest teacher FTE; charter schools (PSA) are far less staffed |
| Has SAT performance declined? | Yes — peaked in 2018–19, hit lowest in 2023–24 with no recovery |
| Does attendance predict performance? | Yes — high-attendance schools consistently outperform across all tests |
| Does gender affect M-STEP scores? | Partially — females lead in ELA; Math and Science are nearly equal |
| Did COVID hurt scores? | SAT and ELA haven't recovered; Math surprisingly rebounded post-COVID |
| Do structural metrics predict SAT? | Weakly — attendance has only 0.13 correlation; student-teacher ratio near zero |

---

## Predictive Model

We framed this as a binary classification task: will a school meet the SAT benchmark or not?

**Model:** Random Forest Classifier (scikit-learn, 100 estimators)  
**Split:** 80/20 train-test  
**Accuracy: 97.17%**

Top predictors by feature importance: M-STEP Social Studies → Teacher FTE → M-STEP Math → M-STEP ELA. Attendance metrics ranked lower than expected given the EDA findings — suggesting other academic factors carry more predictive weight.

> Class imbalance (most schools don't meet the benchmark) limits recall on the positive class (F1: 0.53). Future work: SMOTE or class weighting.

---

## Tech Stack

Python · Pandas · NumPy · Scikit-learn · Matplotlib · Seaborn · Jupyter Notebook

---

## Future Work

- Cross-state comparisons with other U.S. states
- Add socioeconomic indicators (income, school funding, internet access)
- Clustering to group similar schools for targeted interventions
- Address class imbalance to improve minority class prediction

---

## Team

**Course:** CIS 635 — Knowledge Discovery & Data Mining, GVSU

| Name | Contributions |
|---|---|
| Karthika Ganjilenka | Data cleaning, preprocessing, Hypotheses 2, 4 & 6 |
| Devendhar Sangraj | Predictive modeling, Hypotheses 1, 3 & 5 |

*Thanks to Prof. Dr. Kamrul Hasan and the Michigan Department of Education.*
