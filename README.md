# Mobile App Conversion Funnel & Behavioral Analytics

**Author:** Maria Kromulyak, PhD | Quantitative & Product Researcher  
**Tech Stack:** Python (`pandas`, `numpy`, `scipy`, `statsmodels`, `matplotlib`, `seaborn`)  

---

### 📌 Project Overview
This project presents an end-to-end product and behavioral analytics investigation of user event logs (N = 500 unique users; 1,097 raw events) from a newly launched mobile application. The analysis evaluates conversion funnel efficiency, tests statistical differences across acquisition channels and device platforms, models step-to-step transition times, and diagnoses telemetry/UX anomalies.

---

### 📂 Repository Structure
* `mobile_app_funnel_analysis.ipynb` — Complete Jupyter Notebook containing data cleaning, statistical testing, visualizations, and product recommendations.
* `events.csv` — Raw event-level user interaction dataset (`user_id`, `event_type`, `event_timestamp`, `device_type`, `marketing_channel`).

---

### 🔍 Methodology & Analytical Workflow
1. **Data Cleaning & Integrity Checks:** Deduplication of exact log repeats, user-level event frequency screening (bot detection), and validation of repeat purchase behavior.
2. **Conversion Funnel Reconstruction:** Chronological user journey mapping (`open_app` → `registration` → `purchase`) with sequential and overall conversion rate calculations.
3. **Anomaly Detection:** Identification of unregistered direct purchases (guest checkouts) and negative step-transition timestamps (asynchronous logging latency).
4. **Statistical Segmentation & Hypothesis Testing:** 
   * Conversion rate comparison across marketing channels (`ads`, `organic`, `referral`) and device types (`iOS`, `Android`).
   * Calculation of **95% Wilson score confidence intervals** and **Pearson's Chi-square (χ²) tests** for statistical significance.
5. **Time-to-Convert Modeling:** Distribution analysis (mean, median, IQR) of user transition latency across funnel stages.

---

### 💡 Key Findings & Product Recommendations
* **Checkout Friction Bottleneck:** While **78.8%** of users who open the app complete registration, only **43.9%** of registered users complete a purchase (**34.6%** overall conversion), pinpointing the payment/checkout screen as the primary optimization target.
* **Telemetry & Guest Checkout Gaps:** **3.4%** of paying users completed purchases without a logged registration event, and minor timestamp inversions (-2.0 min) were detected—highlighting a need to audit client-side event tracking.
* **Channel & Platform Parity:** Chi-square tests showed no statistically significant conversion differences across marketing channels (p > 0.33) or between iOS and Android (p > 0.34), suggesting marketing budgets should be optimized around CAC and LTV rather than top-of-funnel conversion.
* **High-Intent Rapid Conversion:** With a median total time-to-purchase of **15.0 minutes**, implementing express onboarding or streamlined social login is recommended for A/B testing.

