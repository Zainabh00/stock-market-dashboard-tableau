# 📈 Stock Market Dashboard 2020 (Tableau)

An interactive Tableau dashboard comparing the 2020 stock performance of **Amazon, Apple, Google, Oppo, and Spotify**.

---

## 📌 Questions

1. Which company had the highest return in 2020?
2. Which stock was the most volatile, and which was the most stable?
3. How did trading volume change across the year?

---

## 🗂️ Data

1,265 daily records with Date, Open, High, Low, Close, Volume, and Company.

---

## ✨ What I Did

Created calculated fields:

| Field | Formula |
|---|---|
| Daily Change % | `([Close] - [Open]) / [Open]` |
| Trading Range % | `([High] - [Low]) / [Open]` |
| Volume (M) | `[Volume] / 1000000` |
| First / Last Close | LOD: `{ FIXED [Company] : ... }` |
| Cumulative Return % | `([Close] - [First Close]) / [First Close]` |
| Total Return % | `([Last Close] - [First Close]) / [First Close]` |

Built six views and combined them into one dashboard with a company filter:

- Total return for each company (KPI row)
- Cumulative return trend
- Trading volume by company
- Average trading range by company
- Average daily change by company
- Monthly trading volume heatmap

---

## 📊 Key Findings

- **Spotify** led 2020 with a **107.5%** return, but it was also the most volatile (**4.65%** average daily range).
- **Oppo** was the most stable stock, returning **5.3%**.

---

## 🛠️ Tools

Tableau · Calculated Fields · LOD Expressions

---

## 📁 Files

| File | Description |
|---|---|
| `Stock_Market_Dashboard_2020.twb` | Tableau workbook |

---

👩‍💻 **Zainab Al Obaid** · [LinkedIn](https://www.linkedin.com/in/zainab-al-obaid) · [Portfolio](https://zainabh00.github.io/portfolio/)
