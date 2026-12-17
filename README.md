# Predicting Consumer Satisfaction (OSAT) with Artificial Neural Networks

**Bachelor's Thesis – Degree in Business and Technology, University of Santiago de Compostela**
**Author:** Sara Domínguez Torres

![Cover](img/imagen.jpeg)

## Objective

Build a machine learning model based on artificial neural networks that can **predict the overall satisfaction (OSAT) of fast-food restaurant customers** from their ratings of different aspects of the experience (product quality, price, service, atmosphere, etc.), and compare it with a linear regression model used as a baseline.

## Data

- **Source:** *Sub Sandwich Customer Satisfaction Score* (Kaggle). <!-- Add the exact Kaggle link to the dataset and its license here -->
- **Size:** 4,202 responses and 43 columns (around 2,115 unique respondents, since each person rated several chains).
- **Chains evaluated:** Subway, McDonald's, Firehouse Subs, Panera, Jimmy John's, Chipotle and Jersey Mike's.
- **Target variable:** `OSAT` (*Overall Satisfaction*), on a scale from 1 (not satisfied at all) to 7 (completely satisfied).
- **Input variables:** 40 attributes rated on a numeric scale (taste, ingredient freshness, value for money, speed of service, cleanliness, atmosphere…).

The original `.csv` file was converted to Excel (`data/dataset_completo.xlsx`) and the variable names were translated into Spanish.

## 🗂️ Repository structure

```
├── data/
│   └── dataset_completo.xlsx       # Dataset used
├── notebooks/
│   └── OSAT_PREDICCION.ipynb       # Main notebook: models, metrics and plots
├── src/
│   └── seleccion_variables.py      # Feature importance (Pearson correlation and Information Gain)
├── img/
│   └── imagen.jpeg
├── requirements.txt
└── README.md
```

## Methodology

1. **Data preparation:** split into training (64%), validation (16%) and test (20%) sets; Min-Max scaling fitted on the training data only.
2. **Feature selection:** importance of each attribute measured with Pearson correlation and *Information Gain* (`src/seleccion_variables.py`).
3. **Simple neural network:** 64 → 32 → 1 neurons (ReLU, linear output), Adam optimizer, MSE loss.
4. **Optimized neural network:** 64 → 32 → 16 → 1 neurons with L2 regularization, *Dropout* (30%) and *Early Stopping*.
5. **Linear regression** as a baseline model.
6. **Evaluation** on the test set using MAE, MSE, RMSE and R².

## Results (test set)

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Simple neural network | 0.785 | 1.111 | 0.412 |
| Optimized neural network | 0.756 | 0.996 | 0.528 |
| **Linear regression** | **0.711** | **0.950** | **0.571** |

## Conclusions

- Regularization, *Dropout* and *Early Stopping* **clearly improve the neural network** (R² from 0.41 to 0.53) by reducing overfitting.
- **Linear regression performs best**: the relationship between the rated attributes and satisfaction is mostly linear, so a more complex model brings no advantage.
- The models explain slightly more than half of the variability in OSAT, with an average error of less than one point on the 1–7 scale.
- As a robustness check, when the data is split by respondent (so the same person never appears in both training and test), linear regression achieves a similar R² (≈ 0.55).

## How to run

```bash
git clone https://github.com/saradt1/Prediccion-de-la-satisfaccion-del-consumidor.git
cd Prediccion-de-la-satisfaccion-del-consumidor
pip install -r requirements.txt
jupyter notebook notebooks/OSAT_PREDICCION.ipynb
```

To run the feature selection analysis:

```bash
python src/seleccion_variables.py
```

## Tech stack

Python · pandas · NumPy · scikit-learn · TensorFlow / Keras · Matplotlib · Jupyter
