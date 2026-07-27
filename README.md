# 🏥 App Monetization Strategy: Google Play Store Analysis

**A Data-Driven Business Recommendation on Where to Invest $100,000**

---

## 📊 Live Interactive Dashboard

👉 **[View the Tableau Dashboard Here](https://public.tableau.com/views/Appmonetizationstrategy/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**

![Dashboard Preview](https://github.com/awaliahftr/app-monetization-strategy/blob/adcb6072090a54ceca44db6063330c030ca44438/Images/Dashboard_App_monetization_strategy.png)

---

## 🎯 Business Question

> *"If I have $100,000 to invest in building a new Android app, which category should I choose to maximize Return on Investment?"*

---

## 🔬 Key Statistical Findings

| Finding | Result | Business Meaning |
| :--- | :--- | :--- |
| **Paid vs Free Apps** | Paid apps have higher ratings (p = **0.000014**). | Users perceive paid apps as higher quality. Charge for your app! |
| **App Size vs Rating** | Correlation **r = 0.04** (No meaningful relationship). | Don't waste money making your app huge—size doesn't drive satisfaction. |
| **Market Distribution** | 75% of apps are free (Median Price = $0). | Freemium is the standard. To win, offer premium features. |

---

## 💼 Final Business Recommendation

**Invest in the MEDICAL category.**

| Metric | Value |
| :--- | :--- |
| **Revenue per 1,000 Downloads** | **2.61 cents** (Highest among all categories) |
| **Total Market Size** | 38,193,177 installs |
| **Average Rating** | 4.20 / 5.0 |
| **Paid App Penetration** | 21.0% |
| **Number of Competitors** | Only 395 apps (Low competition) |

**Strategic Roadmap:**
1. **Product:** Build a premium Medical app priced at **$4.99 – $9.99**.
2. **Quality:** Focus on User Experience (target rating > **4.3**).
3. **Size:** Keep the app between **15-25 MB** (statistically proven to be the sweet spot).
4. **Monetization:** Use a **Freemium** model with premium features.

---

## 🛠️ Technical Stack

| Tool | Purpose |
| :--- | :--- |
| **Python (Pandas, NumPy)** | Data cleaning & transformation |
| **Python (Scipy, Matplotlib)** | Statistical analysis (T-Test, Correlation) & visualizations |
| **Jupyter Notebook** | Exploratory analysis & documentation |
| **Tableau Public** | Interactive dashboard & storytelling |
| **Git / GitHub** | Version control & portfolio hosting |

---

## 📂 Repository Structure
```
app-monetization-strategy/
│
├── notebooks/
│ ├── 01_data_cleaning.ipynb 
│ ├── 02_statistical_analysis.ipynb # T-Test, Correlation, Descriptive Stats
│ └── 03_business_recommendation.ipynb # Final recommendation & export
│
├── data/
│ └── clean/
│ └── google_play_clean.csv # Final cleaned dataset
│
├── images/
│ ├── top10_revenue_per_download.png # Revenue per 1K Downloads (Bar Chart)
│ └── market_size_vs_profitability.png # Scatter Plot: Market Size vs Revenue
│
├── recommendation.txt # Exported business recommendation
└── README.md
```
[Link to 01_data_cleaning.ipnyb](https://github.com/awaliahftr/messy-data-wrangling/blob/c02c06ac96d0754c41a3d6dfb0c6c8a3a1aa82fe/notebooks/01_data_cleaning.ipynb)


---

## 📈 Dashboard Preview

**Key Insight:** Medical leads with **2.61 cents per 1,000 downloads**, outperforming Events (0.69¢) and Finance (0.64¢) by 4x.

*Features of the dashboard:*
- Top 10 Revenue Bar Chart (Highlighting Medical)
- Summary Table with key metrics (Installs, Rating, % Paid)
- Scatter Plot: Market Size vs Profitability

---

## 🚀 Next Steps

This project demonstrates the ability to:
1. ✅ Wrangle messy, real-world data.
2. ✅ Apply statistical testing (T-Test, Correlation) to prove business hypotheses.
3. ✅ Build an interactive dashboard for stakeholder communication.
4. ✅ Deliver a concrete, actionable business recommendation.

---

## 🔗 Connect with Me
- [LinkedIn](https://linkedin.com/in/awaliahftr)
- [GitHub](https://github.com/awaliahftr)
- [Tableau Public](https://public.tableau.com/app/profile/awaliah.fitri/vizzes)

---

*Data Source: Google Play Store (9,648 apps analyzed) | Project Duration: 2 Days*
