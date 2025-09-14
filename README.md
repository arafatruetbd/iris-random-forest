# Iris Random Forest Classifier

This project predicts the species of Iris flowers using a **Random Forest Classifier**.  
It is beginner-friendly and demonstrates data exploration, feature visualization, model training, and evaluation.

---

## Dataset

The project uses the **Iris dataset** from `sklearn.datasets`.  
It has 150 samples with 4 features:

- Sepal length
- Sepal width
- Petal length
- Petal width

Target variable: **species** (Setosa, Versicolor, Virginica)

---

## Features

- **Data Visualization:** Scatter plots, pair plots to explore relationships  
- **Random Forest Classifier:** Ensemble of decision trees for classification  
- **Evaluation Metrics:** Accuracy, Classification report, Confusion matrix

---

## How to Run

1. **Clone the repository:**

```bash
git clone https://github.com/arafatruetbd/iris-random-forest.git
cd iris-random-forest
````

2. **Install required packages:**

```bash
pip install -r requirements.txt
```

3. **Open the notebook:**

* Open `iris_rf.ipynb` in **Jupyter Notebook**, **VS Code**, or **Google Colab**.
* Run the notebook **cell by cell** to explore data, train the model, and see predictions.

---

## Example Prediction

```python
# Example: predict species of a new sample
sample = [[5.1, 3.5, 1.4, 0.2]]
prediction = rf_model.predict(sample)
print("Predicted species:", iris.target_names[prediction][0])
```

---

## Folder Structure

```
iris-random-forest/
│
├── iris_rf.ipynb
├── requirements.txt
└── README.md
```

---

## Author

**Arfat Hossain**
GitHub: [arafatruetbd](https://github.com/arafatruetbd)

