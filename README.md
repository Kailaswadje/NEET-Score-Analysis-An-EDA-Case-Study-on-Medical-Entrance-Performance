# 🩺 NEET Score Analysis — An EDA Case Study on Medical Entrance Performance

An exploratory analysis of NEET (National Eligibility cum Entrance Test) performance data — dissecting how Biology, Physics, and Chemistry scores combine into medical entrance outcomes, and what coaching institutes can do about it.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![EDA](https://img.shields.io/badge/Type-EDA%20Case%20Study-success)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualisation-11557C)
![Domain](https://img.shields.io/badge/Domain-Medical%20Entrance%20Analytics-red)

---

## 📌 Context & Problem

NEET is India's single gateway to medical education, with over 2 million candidates competing annually for limited seats — where a handful of marks can shift a rank by thousands. Informed by real coaching-industry experience, this study examines:

- How do **subject-wise contributions** (Biology's 360 vs Physics & Chemistry's 180 each) shape total scores?
- Which subject is the **biggest differentiator** between qualifying and non-qualifying students?
- What **preparation signals** — test series performance, attendance, consistency — predict outcomes?

---

## 📊 Dataset

Candidate-level records covering:

- **Scores** — subject-wise marks (Biology / Physics / Chemistry), total score, percentile/rank
- **Preparation** — mock test series performance, attendance, batch
- **Profile** — attempt number (fresher vs repeater), category, centre

---

## 🔬 Analysis Approach

1. **Data cleaning** — mark validation against NEET's +4/−1 scheme, handling absentees
2. **Univariate analysis** — total and subject-wise score distributions
3. **Subject decomposition** — Biology vs Physics vs Chemistry contribution to total score variance
4. **Threshold analysis** — score patterns around qualification cutoffs
5. **Cohort comparison** — freshers vs repeaters, batch-wise and centre-wise gaps
6. **Consistency analysis** — mock test volatility as a predictor of final performance

---

## 💡 Key Insights

- **Biology is the score engine** (half the paper) — but **Physics is the differentiator**: most students near the cutoff lose their margin there
- **Repeaters improve substantially on average**, but improvement concentrates in their weakest prior subject
- **Consistency beats peaks** — students with stable mock scores outperform volatile scorers with higher single-test bests
- Negative marking punishes aggressive guessing — accuracy-focused strategies outperform attempt-maximisation near the cutoff

---

## 🎯 Recommendations

- Position Physics remediation as the highest-leverage intervention for borderline students
- Track mock-score volatility, not just averages, when flagging at-risk candidates
- Coach explicit attempt strategy (accuracy vs coverage) as seriously as content

---

## 🛠️ Tech Stack

Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

---

## 🚀 How to Run

```bash
git clone https://github.com/Kailaswadje/NEET-Score-Analysis-An-EDA-Case-Study-on-Medical-Entrance-Performance.git
cd NEET-Score-Analysis-An-EDA-Case-Study-on-Medical-Entrance-Performance
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook
```

---

## 👤 Author

**Kailas Wadje** — MSc Data Science & AI, University of Liverpool
*Background: operations & management, Allen Career Institute*
[GitHub](https://github.com/Kailaswadje) · [LinkedIn](https://www.linkedin.com/in/kwadaje/)

⭐ Star the repo if you found it useful!
