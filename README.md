# Ferrocalm Gut Health Analysis

Analysis of an eight-week customer survey about *Ferrocalm*, a gut health food supplement made by Ferryx. The project looks at how symptoms changed for people with different types of irritable bowel syndrome (IBS), and tests whether improvement can be predicted.

*Tools:* Python (pandas, SciPy, scikit-learn, Matplotlib), Power BI (Power Query, DAX), Streamlit

> *About the data:* the real survey is private and is not in this repository. The results below are group totals from the real survey. The data file, the Power BI dashboard and the portal all use *made-up demo data*.

## Key findings

314 people took part, and 270 gave scores at both week 0 and week 8.

| Symptom (0–10) | Week 0 | Week 8 | Change | People who improved |
|---|---|---|---|---|
| Cramping | 4.3 | 2.2 | −48% | 61% |
| Abdominal pain | 5.3 | 2.9 | −45% | 74% |
| Bloating | 6.1 | 3.4 | −44% | 79% |
| Flatulence | 5.9 | 3.7 | −37% | 74% |
| Loose stool | 5.2 | 3.3 | −36% | 67% |
| Constipation | 3.5 | 2.5 | −28% | 50% |

All six changes were statistically significant (Wilcoxon signed-rank test with Holm correction, p < 0.001).

- *Timing:* most of the change came in the first two to four weeks.
- *IBS types:* total symptom scores fell by similar proportions: 35% for IBS-C (constipation), 42% for IBS-D (diarrhoea) and 40% for IBS-M (mixed).
- *Customer opinion:* 76% said they had improved by week 8, and 88% would take it again.
- *People who left early:* even if everyone who left had no improvement, total scores would still be down 35% instead of 40%.

*These results do not show that Ferrocalm caused the change.* There was no control group, so placebo effect, natural ups and downs, or regression to the mean could explain some or all of it.

![Average score for each symptom at week 0 and week 8](images/before_after.png)

![Symptom trends for each IBS type](images/trends_by_ibs_type.png)

## Predictive modelling

*Question:* can answers given at week 0 predict whose total symptom score will fall by at least 30%?

| Model | AUC | Accuracy |
|---|---|---|
| Always guess "improved" | 0.50 | 64% |
| Logistic regression | 0.60 | 66% |
| Random forest | 0.62 | 66% |
| Gradient boosting | 0.58 | 64% |
| Support vector machine | 0.63 | 65% |

Five-fold cross-validation, repeated 10 times.

*Answer: only weakly.* The best model is barely more accurate than always guessing "improved", so it should not be used to advise customers.

The notebook also shows two ways a model can look better than it is:

- *Being given the answer:* a model predicted IBS type with 98% accuracy, but only because IBS type is defined by two of its inputs. Without them, accuracy fell to 51%.
- *Data leakage:* treating each fortnight as a new person raised AUC from 0.52 to 0.82, because the same people were in both training and test data.

![Model performance with the right and wrong way of splitting the data](images/leakage.png)

## What is in this repository

| Path | Contents |
|---|---|
| [notebooks/01_analysis.ipynb](notebooks/01_analysis.ipynb) | Cleaning, exploration, statistical tests, IBS type comparison, dropout check |
| [notebooks/02_modelling.ipynb](notebooks/02_modelling.ipynb) | Model comparison, importance, calibration, learning curve, leakage test |
| [power-bi/](power-bi) | Four-page Power BI dashboard, saved as a Power BI Project |
| [data/demo_data.csv](data/demo_data.csv) | Made-up survey of 200 people with the same columns as the real one |
| [images/](images) | Charts used in this README |

## How to run it

*Notebooks and portal*

bash
pip install -r requirements.txt
jupyter notebook          # then open a file in the notebooks folder
streamlit run app.py      # opens the portal in your browser


The notebooks show saved results from the real survey. Running them again uses the demo data, so the numbers will change and will not match the written answers.

*Power BI dashboard (Windows)*

1. Download the repository and open power-bi/Ferrocalm.pbip in the latest Power BI Desktop.
2. Choose *Home > Refresh*.

## Method

1. *Clean:* make Yes/No answers consistent and keep missing scores as missing, never 0.
2. *Group:* use the IBS types supplied with the data. A score of 3 or more for loose stool, constipation or both at week 0 reproduces 97% of them.
3. *Compare:* test week 0 against week 8 for the same people, overall and for each IBS type.
4. *Check:* test how far early leavers could change the result.
5. *Model:* predict improvement from week 0 answers only, compared with a simple guess.
6. *Share:* present the results in charts, a dashboard and a portal.

## Limitations

- There was no control or placebo group.
- Answers are self-reported, and 44 people did not give week 8 scores.
- IBS types here are based on survey scores.
- Age, sex, diet, medicines and dose taken were not recorded in the data.
- Higher wellbeing answers are assumed to be better, as the survey file had no key.
- The portal is a demo with no login or storage.

## Background

This began as a five-person team project for the Interdisciplinary Group Project module of my master's at the University of the West of England (UWE Bristol) in 2025, using anonymised data supplied by Ferryx. The original files were lost, so I rebuilt the work in December 2026. This version is not the team's original submission, and its methods and results may differ.

This project is for education only. It is not medical advice or a health claim about Ferrocalm. Ferrocalm and Ferryx are names belonging to their owner.

## Author

*Saw Nandar*
