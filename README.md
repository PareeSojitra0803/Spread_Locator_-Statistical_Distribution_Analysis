# 📊 Spread Locator: Statistical Distribution Analysis


## 🔍 Project Overview

This project analyzes customer transaction data to understand the statistical behavior of spending patterns. By applying both discrete and continuous probability distributions, the study evaluates how transaction events occur and how transaction amounts are spread.

The analysis simulates a real-world e-commerce scenario where understanding transaction behavior helps in forecasting demand, detecting unusual payments, and improving financial risk monitoring.

---

## 🎯 Objectives

- Analyze transaction behavior using statistical methods  
- Model success/failure using Bernoulli & Binomial distributions  
- Evaluate transaction frequency using Poisson distribution  
- Examine transaction amount spread (Log-normal & Power Law)  
- Check normality using Q-Q plot  
- Apply Box-Cox transformation to reduce skewness  
- Detect high-value transactions using Z-score  
- Visualize probability behavior using PDF & CDF  

---

## 🗂️ Dataset Description

| Feature | Description |
|--------|-------------|
| transaction_id | Unique transaction identifier |
| customer_id | Unique customer identifier |
| transaction_amount | Amount spent per transaction |
| transaction_date | Date of transaction |
| transaction_count | Number of transactions |
| region | Customer region |
| transaction_status | Success or failure status |

---

## ⚙️ Tasks Performed

- ✔️ Exploratory Data Analysis (EDA)  
- ✔️ Bernoulli & Binomial Modeling  
- ✔️ Poisson Daily Transaction Analysis  
- ✔️ Log-Normal Behavior Check  
- ✔️ Power Law Heavy-Tail Check  
- ✔️ Q-Q Plot Normality Test  
- ✔️ Box-Cox Transformation  
- ✔️ Z-Score Risk Analysis  
- ✔️ PDF & CDF Visualization  

---

## 📸 Key Visual Insights

### 🔹 Transaction Amount Distribution
![Histogram](Visuals/transaction_histogram.png)

### 🔹 Q-Q Plot (Normality Check)
![QQ Plot](Visuals/qq_plot.png)

### 🔹 Box-Cox Transformation Comparison
![BoxCox](Visuals/boxcox_before.png)

---

## 🔗 All Visuals (Clickable)

- [transaction_histogram.png](Visuals/transaction_histogram.png)  
- [qq_plot.png](Visuals/qq_plot.png)  
- [boxcox_before.png](Visuals/boxcox_before.png)  
- [boxcox_after.png](Visuals/boxcox_after.png)  
- [powerlaw_loglog.png](Visuals/powerlaw_loglog.png)  
- [pdf_plot.png](Visuals/pdf_plot.png)  
- [cdf_plot.png](Visuals/cdf_plot.png)  

---

## 🧠 Key Business Insights

- Most transactions are small with a few very large payments  
- Transaction amounts are right-skewed  
- Box-Cox transformation improves normality  
- Daily transactions reasonably follow Poisson behavior  
- High-value transactions are rare but important to monitor  

---

## 🛠️ Tools & Technologies

- Python  
- NumPy  
- Pandas  
- SciPy  
- Scikit-learn  
- Matplotlib  
- Seaborn  
- Jupyter Notebook  

---

## 📁 Repository Structure

```
PR4_Spread_Locator/
│
├── Spread_Locator.ipynb
├── Theory_Notes_PR4.pdf
├── spread_locator_dataset.xlsx
├── README.md
│
└── Visuals/
    ├── transaction_histogram.png
    ├── qq_plot.png
    ├── boxcox_before.png
    ├── boxcox_after.png
    ├── powerlaw_loglog.png
    ├── pdf_plot.png
    └── cdf_plot.png
```

---

## 🚀 How to Run

1. Clone the repository  
2. Install required libraries  
3. Open **Spread_Locator.ipynb** in Jupyter  
4. Run all cells sequentially  

---

## 📌 Important Files (Quick Access)

- 📓 [Notebook](Spread_Locator.ipynb)  
- 📄 [Theory Notes PDF](Theory_Notes_PR4.pdf)  
- 📊 [Dataset](spread_locator_dataset.xlsx)  
- 🖼️ [Visuals Folder](Visuals/)  

---


✨ *This project demonstrates practical application of statistical distribution analysis in a real-world transaction environment.*


>**👤 Author:** Paree G Sojitra  
**🎓 Program:** Mathematics & Advanced Statistics

---