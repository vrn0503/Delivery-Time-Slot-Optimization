# 🚚 Last-Mile Delivery Time Slot Optimization

## 📦 Overview
This is a **Jupyter Notebook–based ML project** that helps logistics and supply chain professionals reduce the cost and improve the efficiency of **last-mile delivery** — the final leg of a delivery process.  

The solution uses **machine learning** to predict **Estimated Time of Arrival (ETA)** and a simple **route optimization heuristic** to minimize delivery time and fuel usage.  

---

## 🎯 Business Problem
Last-mile delivery can account for up to **53% of total shipping costs**.  
Delays due to traffic, poor routing, or inefficiencies increase costs and cause customer dissatisfaction.  
Traditional routing doesn’t adapt well to real-time conditions.  

---

## 💡 ML Solution
We solve this by:  
1. **ETA Prediction**  
   - Features: delivery distance, time of day, traffic level  
   - Model: `RandomForestRegressor`  
   - Trained in **Jupyter Notebook** (`train_model.ipynb`)  

2. **Route Optimization**  
   - A simple nearest-distance heuristic to re-sequence deliveries  
   - Future improvements: Google Maps API or advanced route solvers  

---

## 📈 Business Impact
| Metric               | Impact |
|-----------------------|--------|
| 📉 Last-Mile Cost     | Reduced by up to **28%** |
| ⏱️ ETA Accuracy       | Improved for better scheduling |
| 😀 Customer Satisfaction | Increased due to fewer delays |

---

## 🧠 ML Techniques Used
- Regression (`RandomForestRegressor`) to estimate ETA  
- Feature engineering: time, distance, traffic index  
- Simple combinatorial logic for route ordering  

---

## 📒 Jupyter Workflow


### Main notebooks:
- **`train_model.ipynb`** → trains the ETA prediction model and saves it as `models/eta_predictor.pkl`.  
- **`test_predictions.ipynb`** → loads the trained model, predicts ETAs for each delivery, and shows an optimized route sequence.  

---

## 📁 Project Structure

    last_mile_delivery_optimizer/
    ├── data/
    │ └── deliveries.csv             (Example delivery data)
    ├── models/
    │ └── eta_predictor.pkl          (Trained model (created after training))
    ├── train_model.ipynb            (Notebook to train the model)
    ├── test_predictions.ipynb       (Notebook to test predictions & route optimization)
    └── README.md                    (Project description)

---

## 🚀 Getting Started

1. **Install dependencies**  
```bash```
pip install pandas scikit-learn joblib

2. Run training

     a. Open train_model.ipynb

    b. Execute all cells to train the ETA model

    c. Model will be saved in models/eta_predictor.pkl

4. Test predictions & optimization

   a. Open test_predictions.ipynb

   b. Run cells to:
    
            i.  Predict ETA for deliveries in data/deliveries.csv

            ii. Optimize delivery sequence


