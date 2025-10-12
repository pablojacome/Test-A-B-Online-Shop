# 🧪 A/B Test Analysis: Conversion Optimization

This project analyzes **A/B test results** for an **e-commerce platform** to determine which version (A or B) performs better in terms of **conversion rate** and **average order value**.  
The analysis includes **data cleaning**, **statistical hypothesis testing**, and **anomaly detection** to deliver reliable, data-driven business insights.

---

## 🎯 Objective

To determine the **winning variant** in an A/B test by analyzing:

- Conversion rates and average order values between groups A and B  
- Data contamination, outliers, and statistical anomalies to ensure robust conclusions  

---

## 🛠️ Technologies Used

- **Python:** pandas, numpy, seaborn, matplotlib  
- **Statistical Analysis:** scipy.stats (*Mann-Whitney U test*, *Levene test*)  
- **Frameworks:** ICE and RICE for hypothesis prioritization  
- **Jupyter Notebook:** Interactive analysis environment  
- **CSV Datasets:** Hypotheses, orders, and visits data  

---

## 🔑 Key Steps

### 1. Data Cleaning & Contamination Handling
- Removed **81 contaminated orders** from users appearing in both groups  
- Applied **first-order principle** to maintain original group assignment  
- Converted date columns to `datetime` format for temporal consistency  

### 2. Hypothesis Prioritization
- Applied **ICE** framework (*Impact × Confidence ÷ Effort*)  
- Applied **RICE** framework (*Reach × Impact × Confidence ÷ Effort*)  
- Identified top-priority hypotheses for A/B testing  

### 3. A/B Test Analysis
- Calculated **cumulative metrics** (revenue, conversion rate, order size)  
- Identified **statistical anomalies** using 95th and 99th percentiles  
- Conducted **Mann-Whitney U tests** for non-parametric group comparison  

### 4. Anomaly Detection & Filtering
- Detected **62 anomalous users** (>2 orders or >\$430 order value)  
- Re-ran filtered analysis to confirm statistical robustness  

---

## 📈 Results

### Hypothesis Prioritization
**ICE Top 3:**
1. Discount promotions (16.2)  
2. Traffic channels (13.3)  
3. Subscription forms (11.2)

**RICE Top 3:**
1. Subscription forms (112.0)  
2. Product recommendations (56.0)  
3. Traffic channels (40.0)

---

### A/B Test Performance (Filtered Data)
- **Group A Visitors:** 20,545  
- **Group B Visitors:** 20,629  
- **Conversion Rate Difference:** Group B outperformed by **+16.4% (p = 0.01065)**  
- **Average Order Size:** No significant difference *(p = 0.842, −4.4% relative)*  

---

### Data Quality Improvements
- **Contaminated Orders Removed:** 81 (6.8% of total)  
- **Anomalous Users Identified:** 62 with extreme patterns  
- **Statistical Significance Maintained:** *p < 0.05* after data cleaning  

---

### Final Recommendation
- 🏆 **Winner:** Group **B**, with statistically significant improvement in conversion rate  
- 💰 **Business Impact:** +16.4% conversion rate increase  
- ✅ **Decision:** Stop test and **implement variant B** sitewide  

---

