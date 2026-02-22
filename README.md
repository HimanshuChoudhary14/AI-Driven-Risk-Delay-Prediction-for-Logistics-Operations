 # 🤖 AI-Driven Risk & Delay Prediction for Logistics Operations

## 📌 Project Description
An **AI-driven decision support system** designed to predict shipment risk levels and delivery delays in logistics operations.  
The system helps organizations move from **reactive delay management** to **proactive, data-driven decision-making**, reducing operational costs and improving customer satisfaction.

---

## 🏢 Business Context
A large logistics and supply chain company manages thousands of shipments per month across multiple routes, ports, and distribution centers.  
Despite using GPS tracking, IoT sensors, and traffic feeds, the company faces:

- Frequent delivery delays  
- High operational costs due to late shipments  
- Cargo quality degradation in extreme conditions  
- Uncertain risk assessment before shipment arrival  

Each delayed shipment results in **financial penalties, customer dissatisfaction, and brand reputation loss**.

---

## 🎯 Core Business Problem
The organization needs a machine learning system that can:

- Predict **shipment risk classification** (Low / Moderate / High)
- Estimate **delay probability** and **expected deviation hours**
- Identify **key operational risk factors**
- Trigger **automated interventions** for High Risk shipments

---

## 📊 Dataset Information
- **Source:** Kaggle  
- **Dataset Name:** `dynamic_supply_chain_logistics_dataset.csv`  
- **Link:**  
  https://www.kaggle.com/datasets/datasetengineer/logistics-and-supply-chain-dataset

---

## 🧪 Analytical Objectives

### 🔹 Descriptive Analytics
- Analyze delay patterns
- Study impact of traffic, weather, ports, and route risk
- Evaluate supplier reliability impact
- Identify seasonal trends in delay probability

### 🔹 Diagnostic Analytics
- Identify top features influencing delivery delays
- Validate whether “High Risk” reflects real deviation hours
- Detect data quality issues (missing values, anomalies)

---

## 🧹 Data Cleaning & Preprocessing
- Missing value detection and handling
- Clipping unrealistic values (fuel consumption, temperature, ETA deviation)
- Handling negative delivery deviation values with business logic
- Ordinal encoding of risk classification:
  - Low Risk → 0  
  - Moderate Risk → 1  
  - High Risk → 2  
- Duplicate row detection and removal
- Feature engineering:
  - Hour of day
  - Weekend indicator
  - Distance proxy using GPS coordinates

---

## 📈 Exploratory Data Analysis (EDA)
- Boxplot of delivery deviation vs risk class
- Correlation analysis of congestion, weather, route risk
- Monthly delay probability trends
- Temperature impact on cargo condition
- Supplier reliability vs shipment risk
- Fuel consumption vs delivery delay analysis

---

## 🤖 Machine Learning Models

### 🔹 Classification
- RandomForestClassifier
- GradientBoostingClassifier
- Class imbalance handling using `class_weight='balanced'`

### 🔹 Regression
- Linear Regression for delay probability estimation

---

## 📏 Model Evaluation
- Accuracy, Precision, Recall, F1-score
- Confusion Matrix analysis
- High Risk class recall optimization
- Feature importance-based selection

---

## 💼 Business Impact Analysis

### 🔹 Cost of Delays
- Monthly shipments: **10,000**
- Cost per delayed shipment: **₹12,000**
- Annual loss estimation due to delays

### 🔹 AI-Based Savings Scenario
- High Risk recall: **~88%**
- Delay reduction: **5.18 → 2.5 hours**
- Cost per hour of delay: **₹2,300**
- Annual savings calculation
- ROI estimation considering development and maintenance cost

---

## ⚙️ Automated Actions for High Risk Shipments
Based on model insights, the system can trigger:

1. **Alternate route suggestions** for drivers  
2. **Warehouse pre-alert and priority unloading**  
3. **Proactive customer notifications and rescheduling**

---

## 🧠 Technologies Used
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- Flask (for web interface)  
- Random Forest & Gradient Boosting models  

---

## 🏁 Conclusion
This project demonstrates how **AI-powered predictive analytics** can significantly reduce logistics delays, optimize operational costs, and improve service reliability by enabling **proactive and automated decision-making**.

---

## 👨‍💻 Author
**Himanshu Choudhary**  
AI / Machine Learning Project
