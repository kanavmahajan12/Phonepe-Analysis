# 📱 PhonePe Transaction \& User Analysis (2018–2021)

A data analysis project built using **Python, Pandas, Matplotlib and Seaborn** on PhonePe's
transaction and user data across all Indian states and districts from 2018 to 2021.

\---

## 📁 Dataset

The dataset is an Excel file (`phonepe.xlsx`) with **5 sheets**:

|Sheet Name|Description|
|-|-|
|`State\_Txn and Users`|State-level transaction amount, count, registered users and app opens|
|`State\_TxnSplit`|Transaction type breakdown per state and quarter|
|`State\_DeviceData`|Device brand-wise registered users per state|
|`District\_Txn and Users`|District-level transaction and user data|
|`District Demographics`|Population and area data for each district|

* `txn\_state` — 500 rows
* `txn\_district` — 10,000 rows

\---

## 🛠️ Tools \& Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Google Colab + Google Drive

\---

## 📊 Analysis Performed

1. **Data Loading** — Imported 5 sheets from Excel via Google Drive into Google Colab
2. **Data Cleaning** — Null value check, missing percentage calculation, filling NaN in Amount column
3. **Basic EDA** — `.describe()`, `.info()`, data types, shape of all dataframes
4. **State \& District Count** — 36 states/UTs, 732 total districts, UP has max 75 districts
5. **Transaction Analysis** — Total, state-wise, top 5 and bottom 5 states by transaction amount
6. **Transaction Type Analysis** — Most frequent transaction type per state per quarter
7. **Device Brand Analysis** — Top brand per state; brand-wise user ratio using merged dataframes
8. **Population vs Users Ratio** — Registered users as proportion of state population with color-coded bar chart
9. **Average Transaction Value** — Per state (top 5 and bottom 5)
10. **Average Transaction Amount Per User** — State-wise using total amount / registered users
11. **App Opens Trend** — Quarterly line chart across all years and states
12. **Population Density vs Transactions** — Correlation between density and transaction count
13. **Quarterly Transaction Trend** — Line chart for Uttar Pradesh showing quarterly growth
14. **Transaction Type Distribution** — Pie chart for UP (2021 Q2)

\---

## 🔑 Key Findings

* 🏦 **Total transaction amount** in India from 2018–2021 is **₹35 Lakh Crore**
* 🥇 **Telangana** leads all states with **₹4.5 Lakh Crore** in transactions
* 🏝️ **Lakshadweep** has the lowest transaction amount at just **₹19 Crore**
* 📱 **Xiaomi** is the most used mobile brand across most Indian states on PhonePe (2018–2021)
* 💳 **Financial Services** is the most frequent transaction type across all states
* 🏙️ **Delhi** has more registered PhonePe users than its population — indicating multiple accounts or migrant users
* 🔄 **Peer-to-Peer** transactions dominate in Uttar Pradesh — indicating a merchant adoption gap
* 📈 App opens **spiked in 2019 Q2** — driven by the COVID era pushing digital payments adoption
* 🌆 **North 24 Parganas (West Bengal)** is the most populous district — high business potential
* 🔗 **Population Density and Transactions** show a positive correlation
* 📊 **Karnataka** (IT capital) has only **42%** user penetration — huge untapped market
* 💼 **Maharashtra** (financial capital) has only **35%** user penetration
* 🌍 **Uttar Pradesh** has only **14%** user penetration despite being India's most populated state

\---

## 💡 Revenue Growth Recommendations

1. **Partner with Xiaomi** — Negotiate to pre-install PhonePe on Xiaomi devices or offer new user coupons since Xiaomi dominates device usage across states
2. **Focus on Karnataka \& Maharashtra** — IT and financial capitals with very low user penetration; targeted campaigns can drive massive growth
3. **Expand aggressively in Uttar Pradesh** — Only 14% penetration despite being India's most populated state; huge untapped potential
4. **Deploy merchant onboarding teams in UP** — Peer-to-Peer dominance shows lack of merchant scan codes; adding merchants will drive service-based transactions
5. **Target North 24 Parganas (West Bengal)** — Most populous district; ideal for focused advertising and on-ground campaigns
6. **Leverage COVID-era growth momentum** — The 2019 Q2 spike shows users adopt digital payments during low-contact situations; market during similar events

\---

## 📂 Project Structure

```
phonepe-analysis/
│
├── Phonepe\_project.ipynb    # Main analysis notebook
├── README.md                # Project overview (this file)
└── requirements.txt         # Python dependencies
```

\---

## ▶️ How to Run

1. Clone this repository

```bash
   git clone https://github.com/your-username/phonepe-analysis.git
   ```

2. Install dependencies

```bash
   pip install -r requirements.txt
   ```

3. Open the notebook

```bash
   jupyter notebook Phonepe\_project.ipynb
   ```

> \*\*Note:\*\* The dataset is loaded from Google Drive via Google Colab. Update the file path in Cell 4 of the notebook if running locally.

\---

## 📦 Requirements

```
pandas
numpy
matplotlib
seaborn
```

\---

## 👤 Author

**Your Name**

* GitHub: \[[@](https://github.com/your-username)kanavmahajan12](https://github.com/kanavmahajan12/Phonepe-Analysis)
* LinkedIn: \[Kanav Mahajan](www.linkedin.com/in/kanav-mahajan1)

\---

## 📄 License

This project is for educational purposes only. PhonePe data used belongs to its respective owners.

