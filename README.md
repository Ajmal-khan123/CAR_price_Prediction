# 🌸 Classifying Iris Species with K-Nearest Neighbors (KNN)

A beginner-friendly Machine Learning project that classifies Iris flowers into three species (**Setosa**, **Versicolor**, and **Virginica**) based on sepal and petal measurements using the **K-Nearest Neighbors (KNN)** algorithm.

## 📊 Dataset Overview
The project uses the classic **Iris Dataset** built into `scikit-learn`:
* **Total Samples:** 150 flowers (50 per species)
* **Features (4):** Sepal length (cm), Sepal width (cm), Petal length (cm), Petal width (cm)
* **Target Classes (3):** `setosa` (0), `versicolor` (1), `virginica` (2)

## 🛠️ Tech Stack & Libraries
* **Python 3**
* **NumPy & Pandas** – Data manipulation and array handling
* **Matplotlib & Seaborn** – Exploratory Data Analysis (Pairplots & Pointplots)
* **Scikit-Learn** – Data splitting (`train_test_split`) and KNN Classification (`KNeighborsClassifier`)

## ⚙️ Model & Workflow
1. **Data Exploration:** Inspected dataset shapes, feature names, and target distributions.
2. **Train-Test Split:** Split the dataset into **75% training data (112 samples)** and **25% testing data (38 samples)** using `random_state=0`.
3. **Visualization:** Visualized feature relationships and distributions using Seaborn pairplots and pointplots.
4. **Model Training:** Trained a `KNeighborsClassifier` (`n_neighbors=5`, `algorithm='ball_tree'`, `metric='minkowski'`, `p=2`, `leaf_size=33`).
5. **Prediction & Evaluation:** Tested the model on unseen flower measurements and evaluated performance on the test set.

## 📈 Results
* **Test Accuracy:** **97.37%**

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```
2. Install the required dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn jupyter
   ```
3. Launch Jupyter Notebook and open `KNN_Classifier.ipynb`:
   ```bash
   jupyter notebook
   ```
