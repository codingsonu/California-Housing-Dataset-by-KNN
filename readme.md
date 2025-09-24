# California Housing Dataset - KNN Regression

This project demonstrates predicting **median house values** using the **California Housing dataset** with the **K-Nearest Neighbors (KNN) Regression** model in Python.

## 📊 Dataset

- **Dataset Name:** California Housing
- **Source:** `sklearn.datasets.fetch_california_housing()`
- **Features Used:**
  - `MedInc` → Median income of households
  - `HouseAge` → Median house age
  - `AveRooms` → Average number of rooms per household  
    _(You can also include more features for improved performance)_
- **Target:** `MedHouseVal` → Median house value

---

## 🛠️ Tech Stack

- **Python** → Core programming
- **Pandas & NumPy** → Data handling & preprocessing
- **Scikit-learn** → KNN Regression, train-test split, metrics
- **Matplotlib / Seaborn** → Data visualization (optional)

---

## 🔹 Project Description

1. **Load Dataset:** Using `fetch_california_housing()` from sklearn.
2. **Select Features:** Only `MedInc`, `HouseAge`, and `AveRooms` are used for this project.
3. **Train-Test Split:** Dataset is split into training and testing sets.
4. **Scaling Features:** StandardScaler is applied (important for KNN).
5. **KNN Regression:** Model is trained using `KNeighborsRegressor`.
6. **Evaluation:**
   - **Mean Squared Error (MSE)**
   - **R² Score**

---

## 🔹 Sample Results

```txt
Mean Squared Error: 0.3920
R² Score: 0.7008
```
