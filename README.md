```markdown
# Zero Downtime: Predictive Maintenance for NASA Turbofan Engines

## 📌 Project Overview

In the aviation industry, engine failure is unacceptable due to safety risks and high costs. Traditional maintenance approaches either react too late or replace components too early.

This project focuses on **Predictive Maintenance (PdM)** — using machine learning to **predict the Remaining Useful Life (RUL)** of turbofan engines so that maintenance can be performed at the optimal time.

The solution is built using the **NASA CMAPSS Turbofan Engine Dataset (FD001)** and demonstrates how sensor data can be used to accurately track engine degradation and anticipate failure.

---

## 🎯 Objectives

- Predict the **Remaining Useful Life (RUL)** of aircraft engines  
- Prevent unexpected engine failures  
- Reduce maintenance costs  
- Enable **zero unplanned downtime**

---

## 📊 Dataset Description

**Dataset:** NASA CMAPSS – FD001 subset  

### Key Characteristics:
- Multivariate time-series data  
- 21 sensor readings per engine cycle  
- Each engine starts healthy and degrades until failure  
- Target variable: **RUL (Remaining Useful Life)** measured in cycles  

---

## 🧹 Data Preprocessing

### 1. Sensor Cleaning
- Identified **dead sensors** with zero variance  
- Removed **7 non-informative sensors** to reduce noise  
- Retained sensors that clearly show degradation trends  

### 2. RUL Clipping
- Applied **RUL thresholding (max = 125 cycles)**  
- Helps the model focus on meaningful degradation  
- Prevents learning noise from early healthy engine life  

---

## 🧠 Modeling Approach

Multiple machine learning models were evaluated:

| Model | Purpose |
|------|--------|
| Linear Regression | Baseline |
| Support Vector Regressor (SVR) | Non-linear modeling |
| Random Forest | Ensemble learning |
| **XGBoost Regressor** | **Final model (best performance)** |

### Why XGBoost?
- Captures complex non-linear relationships  
- Handles multivariate sensor data effectively  
- Provides high accuracy with efficient training  

---

## 📈 Results

- Model evaluated using **Root Mean Squared Error (RMSE)**  
- Successfully predicts degradation trends  
- Clearly identifies the **failure zone (last ~30 cycles)**  
- Performs well on unseen test engines  

---

## 🚀 Key Outcomes

- Accurate Remaining Useful Life prediction  
- Improved safety through early failure detection  
- Reduced maintenance waste  
- Scalable approach for real-world predictive maintenance systems  

---

## 🛠️ Tech Stack

- Python  
- NumPy, Pandas  
- Scikit-learn  
- XGBoost  
- Matplotlib / Seaborn  
- (Optional) Streamlit for visualization  

---

## 📂 Project Structure

```

├── data/
│   └── NASA_CMAPSS_FD001
├── notebooks/
│   └── EDA_and_Modeling.ipynb
├── models/
│   └── xgboost_model.pkl
├── README.md

```

---

## 📌 Future Improvements

- Use LSTM / GRU models for sequence learning  
- Add real-time monitoring dashboard  
- Extend to other CMAPSS subsets (FD002–FD004)  
- Deploy model using Streamlit or FastAPI  

---

## 📜 License

This project is for educational and research purposes.  
NASA CMAPSS dataset is publicly available.

---

## 👤 Author

**Bishal Sarkar**  
Engineering Student | Machine Learning & Data Science Enthusiast  

If you found this useful, ⭐ the repository!
```
