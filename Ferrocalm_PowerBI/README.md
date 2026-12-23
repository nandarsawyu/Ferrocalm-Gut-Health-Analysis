# Ferrocalm Power BI Report

**Prepared by:** Saw Nandar
**Data:** eight-week customer survey supplied by Ferryx (314 participants)

> This report gives group results from the real survey, which is private. The Power BI file shared on GitHub contains made-up demo data, so its numbers will not match this report.

## 1. Summary

Customers reported fewer gut symptoms after eight weeks of taking Ferrocalm.

- Average scores for **all six symptoms fell**, by 28% to 48%.
- **76%** said they had improved by week 8.
- **64%** saw their total symptom score fall by at least 30%.
- **88%** would take Ferrocalm again.
- Total scores fell by similar proportions in the three main IBS types (35% to 42%).

**The survey had no comparison group, so these results do not prove that Ferrocalm caused the change.** A controlled trial is the main recommendation.

## 2. Purpose

Ferryx makes Ferrocalm, a food supplement for gut health. The dashboard answers four questions:

1. How do symptoms change over eight weeks?
2. Do the changes differ between IBS types?
3. How do customers feel, and what do they think of the product?
4. How can new survey data be added without rebuilding the charts?

## 3. Data

Participants answered at weeks 0, 2, 4, 6 and 8. They scored six symptoms from 0 to 10 and six wellbeing questions from 1 to 4.

| IBS type | Participants | Gave week 8 scores |
|---|---|---|
| IBS-D (diarrhoea) | 132 | 113 |
| IBS-M (mixed) | 119 | 102 |
| IBS-C (constipation) | 57 | 50 |
| Unclassified | 6 | 5 |
| **Total** | **314** | **270** |

**How the data was prepared in Power Query**

- Reshaped from one column per week to one row per person, week and question.
- Made the mixed `Y`, `y`, `N` and `n` answers consistent.
- Kept missing answers blank, because a 0 would wrongly mean "no symptoms".
- Labelled the 10 people who gave more than one price answer as "Multiple".

## 4. Findings

### 4.1 Symptoms

These averages use only the 270 people who answered at both week 0 and week 8.

| Symptom | Week 0 | Week 8 | Change |
|---|---|---|---|
| Cramping | 4.3 | 2.2 | −48% |
| Abdominal pain | 5.3 | 2.9 | −45% |
| Bloating | 6.1 | 3.4 | −44% |
| Flatulence | 5.9 | 3.7 | −37% |
| Loose stool | 5.2 | 3.3 | −36% |
| Constipation | 3.5 | 2.5 | −28% |

Most of the fall came in the first two to four weeks. Scores then levelled off.

### 4.2 IBS types

| IBS type | Total at week 0 (0–60) | Total at week 8 | Change |
|---|---|---|---|
| IBS-D | 26.2 | 15.2 | −42% |
| IBS-M | 36.5 | 21.8 | −40% |
| IBS-C | 27.7 | 17.9 | −35% |

- **Main symptoms improved.** Constipation fell 37% in IBS-C, and loose stool fell 41% in IBS-D.
- **IBS-M started with the highest total score,** so it had the most room to fall.
- **Two scores rose from a very low start.** Constipation in IBS-D went from 0.5 to 1.1, and loose stool in IBS-C went from 0.8 to 1.3. The percentages look large (+107% and +68%), but the scores stayed low.

The Unclassified group is too small to draw conclusions from.

### 4.3 How customers felt

| | Week 2 | Week 4 | Week 6 | Week 8 |
|---|---|---|---|---|
| Said "improved" or "much improved" | 60% | 69% | 72% | 76% |

All six wellbeing averages rose. Quality of life changed most, from 2.1 to 2.7 out of 4. This assumes that a higher answer is better, which Ferryx should confirm.

### 4.4 Product feedback

| Question | Said yes (of 271) |
|---|---|
| Easy to take | 99% |
| Likes the capsule | 97% |
| Would take again | 88% |

People who left the survey early did not answer these questions, so the results may look better than they would for everyone.

## 5. Dashboard design

| Page | What it shows | Filter |
|---|---|---|
| **Overview** | Headline numbers, IBS types, improvement by week, week 0 vs week 8 | IBS type |
| **IBS types** | Symptom trends and tables of change for each type | Symptom |
| **Wellbeing and feedback** | Wellbeing trends, product feedback, price answers | IBS type |
| **Participant progress** | One person's scores over time | Participant |

**Data model:** a `Participants` table (one row per person) links to `Scores`, `Wellbeing`, `Improvement` and `Feedback`.

**Measures:** 15 DAX measures calculate the results. The main ones are:

| Measure | What it calculates |
|---|---|
| `Week 0 score`, `Week 8 score` | Average scores for people who answered both weeks |
| `Change in score` | Percentage change between those two averages |
| `Improved at week 8` | Share who answered "improved" or "much improved" |
| `Symptoms down 30%+` | Share whose total score fell by at least 30% |
| `Would take again` | Share who said yes |

Comparing the same people at both weeks matters. Otherwise, people leaving the survey could change the average even if nobody's symptoms changed.

**New data:** enter the path of a new CSV in the `DataFile` parameter and refresh. The file needs the same column names.

## 6. Limitations

- There was no control or placebo group. Placebo effect, natural ups and downs, or very high starting scores drifting back towards average could explain some or all of the change.
- Answers are self-reported.
- 44 people did not give week 8 scores.
- Age, sex, diet, medicines and dose are not in the data.
- The survey file has no key for price codes 1 to 4, so the price answers cannot be interpreted yet.

## 7. Recommendations

1. **Run a randomised, placebo-controlled trial** before making claims about what Ferrocalm does.
2. **Get compliance advice before using these results in marketing.** Health claims for food supplements are regulated in Great Britain.
3. **Watch the two scores that rose:** constipation in IBS-D and loose stool in IBS-C.
4. **Ask people why they leave the survey.**
5. **Record more about each person,** such as age, diet, medicines and dose.
6. **Create a key for every survey code,** including price and the wellbeing scale.

## 8. Conclusion

Customers reported lower symptom scores, better wellbeing and high satisfaction over eight weeks, with similar changes across the main IBS types. The dashboard makes these patterns easy to explore and can be refreshed with new data. The results are encouraging, but only a controlled trial can show whether Ferrocalm is the cause.

---

*This is an education and portfolio project. It is not medical advice, a health claim or an official Ferryx publication.*
