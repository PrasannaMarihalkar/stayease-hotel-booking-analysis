<div align="center">

# 🏨 StayEase — Hotel Booking Intelligence

### Turning 102,658 raw booking records into a boardroom-ready action plan

<img src="https://img.shields.io/badge/Python-3.10-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?style=for-the-badge&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/Seaborn-Visualization-2E8B57?style=for-the-badge" />
<img src="https://img.shields.io/badge/SciPy-Statistical%20Testing-8E44AD?style=for-the-badge&logo=scipy&logoColor=white" />
<img src="https://img.shields.io/badge/Status-Complete-2E8B57?style=for-the-badge" />

**[📊 View Full Report](report/StayEase_Investigation_Report_Portfolio.pdf)** · **[📓 Run the Notebook](notebooks/StayEase_ML_Lab1_Analysis.ipynb)** · **[🖼️ Visualization Portfolio](report/StayEase_Visualization_Portfolio.pdf)**

</div>

<br>

## 💡 The Story in One Line

> StayEase doesn't have a demand problem — bookings are healthy. It has a **retention problem**: 28.5% of bookings cancel, costing an estimated **€11.8M** in unrealised revenue (ADR in EUR from the Hotel Booking Demand dataset, Antonio et al., 2019, CC BY 4.0) — and the data pinpoints exactly why.

<br>

## 📈 What the Data Revealed

| # | Insight | Evidence |
|---|---------|----------|
| 🕐 | **Lead time is the #1 cancellation driver** | 9% cancel rate (0–7 days out) → **49%** (365+ days out) |
| 🚩 | **A deposit policy that's backfiring** | "Non-Refundable" bookings cancel at **97%** — the opposite of what the policy should do |
| 🏢 | **Channel quality varies wildly** | Travel Agents: **32%** cancellation · Corporate: **13%** |
| 💰 | **Revenue exposure is material** | **€11.8M** of **€34.8M** potential revenue sits in cancelled bookings |
| 🔁 | **Loyalty pays off — literally** | Repeat guests cancel **3–4× less**, yet are just **3.8%** of all bookings |
| 🎯 | **Engagement predicts commitment** | Cancel rate drops from **35% → 5%** as special requests go from 0 → 5 |

<br>

## 🖼️ The Charts That Prove It

<div align="center">
<img src="figures/v2_cancellation_by_leadtime.png" width="48%" />
<img src="figures/v6_deposit_cancellation.png" width="48%" />
<br>
<img src="figures/v5_channel_cancellation.png" width="48%" />
<img src="figures/v14_revenue_at_risk.png" width="48%" />
</div>

<sub>All 12 charts — each with objective, interpretation, and business significance — are in the [Visualization Portfolio](report/StayEase_Visualization_Portfolio.pdf).</sub>

<br>

## 🛠️ How I Got There

```
🔍 Audit          →  9 data quality issues found (duplicates, hidden nulls, outliers, redundant cols)
🧹 Clean          →  Every decision logged: what, why, what I rejected instead
📊 Explore        →  Chi-square tests + correlation analysis across 15+ business relationships
📌 Translate      →  Every chart answers "so what?" — not just "what happened"
✅ Recommend      →  7 evidence-backed actions mapped directly to the data that supports them
```

No black-box cleaning. No unexplained drops. Every row removed and every column engineered is justified in the [Decision Log](report/StayEase_Decision_Log.pdf).

<br>

## 📂 Repo Structure

```
├── 📁 data/
│   ├── StayEase_Cleaned_Dataset.csv      → raw input (102,658 rows)
│   └── StayEase_Final_Cleaned.csv        → analysis-ready output (89,225 rows)
├── 📁 notebooks/
│   └── StayEase_ML_Lab1_Analysis.ipynb   → full pipeline: clean → explore → test → visualize
├── 📁 figures/                            → 12 standalone charts (PNG)
├── 📁 report/
│   ├── StayEase_Investigation_Report_Portfolio.pdf  → executive findings + recommendations
│   ├── StayEase_Decision_Log.pdf                    → every cleaning decision, justified
│   └── StayEase_Visualization_Portfolio.pdf         → chart-by-chart breakdown
├── requirements.txt
└── README.md
```

<br>

## ⚡ Quick Start

```bash
git clone https://github.com/PrasannaMarihalkar/stayease-hotel-booking-analysis.git
cd stayease-hotel-booking-analysis
pip install -r requirements.txt
jupyter notebook notebooks/StayEase_ML_Lab1_Analysis.ipynb
```

<br>

## 🧰 Tech Stack

<div align="left">
<img src="https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/-Pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/-NumPy-013243?style=flat-square&logo=numpy&logoColor=white" />
<img src="https://img.shields.io/badge/-Matplotlib-11557C?style=flat-square" />
<img src="https://img.shields.io/badge/-Seaborn-2E8B57?style=flat-square" />
<img src="https://img.shields.io/badge/-SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white" />
<img src="https://img.shields.io/badge/-Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" />
</div>

<br>

## 👤 About

**Prasanna Marihalkar** — Computer Science & Engineering student building toward data-focused software roles. R&D contributor on an LLM-powered dialogue engine (FastAPI, Groq, Supabase); competitive programmer (400+ problems solved).

📫 Open to Data Analyst / Software Engineering opportunities — let's connect.

<div align="center">
<sub>⭐ If this analysis was useful or interesting, consider starring the repo</sub>
</div>
