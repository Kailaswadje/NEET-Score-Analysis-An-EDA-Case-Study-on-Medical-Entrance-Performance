# NEET Score Analysis — EDA Case Study (Medical Entrance Performance)

An exploratory data analysis of **2,000 NEET aspirants' results** across 6 regional centres, 3 academic batches, and up to 3 exam attempts — using NEET's real marking scheme (Biology 360, Physics 180, Chemistry 180, Total 720) to identify at-risk students and target academic interventions.

## Business Objective

For a medical-entrance coaching institute, two questions drive resource allocation: *who is at risk of not qualifying, and does repeating the exam actually help?* This analysis answers both with data, alongside centre-level and subject-level performance diagnostics.

## Dataset

| Property | Detail |
|---|---|
| Records | 2,000 students × 12 columns |
| Coverage | 6 regions (Mumbai, Pune, Nagpur, Aurangabad, Latur, Nanded) · 3 batches (2022-23 to 2024-25) |
| Marking scheme | Biology /360 · Physics /180 · Chemistry /180 · Total /720 |
| Attempts | 1st: 978 · 2nd: 714 · 3rd: 308 students |
| Metrics | Subject scores, total, percentile, rank, qualification (≥360/720), attempt number |
| Data quality | No missing values, no duplicates; score ranges validated against maximum marks |

## Headline Findings

**Qualification & cohort health**
- **73.2% of students qualified** (scored ≥360/720); average total 452.0/720
- Batch trend: 74.5% → 75.0% → **69.5% in 2024-25 — a 5.5-point drop that warrants investigation**
- Female students slightly outperform: 74.2% vs 72.0% qualification

**At-risk segmentation (the actionable core)**
- **504 students (bottom quartile, ≤352/720) flagged as at-risk** — a ready-made intervention list
- Pune (95) and Latur (92) contribute the most at-risk students; the risk is gender-balanced (256 F / 248 M)

**Do repeat attempts pay off?**
- Average totals inch upward: 450.6 (attempt 1) → 451.6 (attempt 2) → 457.4 (attempt 3) — **just +6.8 marks by the third attempt**, with qualification rates essentially flat (~73%)
- Honest implication: simply repeating without a changed preparation strategy yields marginal gains — repeat aspirants need a *different* programme, not another lap of the same one

**Subject balance & structure**
- Subject performance is nearly identical as a percentage of maximum marks: Biology 62.9%, Chemistry 62.7%, Physics 62.5%
- Biology correlates 0.984 with total score — mechanically expected since it carries half the paper (360/720), which is why Biology consistency matters most for qualification

**Regional picture**
- **Nanded leads** (77.6% qualified, 464.1 average); **Latur trails** (69.9%, 439.4) — a 7.7-point gap marking Latur as the priority centre

## Analysis Approach

1. **Data Profiling & Validation** — structure, completeness, and score-range checks against NEET maximums
2. **Univariate Analysis** — subject, total, percentile, and rank distributions
3. **Segment Analysis** — qualification sliced by region, gender, batch, and attempt number
4. **At-Risk Identification** — bottom-quartile threshold with region/gender breakdowns
5. **Attempt-Effect Analysis** — score progression across 1st, 2nd, and 3rd attempts

## Recommendations

1. **Enrol the 504 at-risk students in structured mentoring now**, prioritising Pune and Latur centres
2. **Redesign the repeater programme** — flat attempt-over-attempt gains show repetition alone isn't working
3. **Investigate the 2024-25 batch dip** (69.5% vs 75.0%) before it becomes a trend
4. **Anchor preparation around Biology consistency** — at half the total marks, it is the qualification workhorse

## Tech Stack

`Python` · `pandas` · `NumPy` · `seaborn` / `matplotlib`

## Repository Structure

```
├── NEET_Score_Analysis_EDA.ipynb   # Full analysis notebook
├── neet_scores_dataset.csv         # Dataset (2,000 students)
└── README.md
```

## How to Run

```bash
pip install pandas numpy seaborn matplotlib
jupyter notebook NEET_Score_Analysis_EDA.ipynb
```

---

*Author: Kailas Wadje — MSc Data Science & AI, University of Liverpool. Inspired by operations experience at Allen Career Institute, Nanded.*
