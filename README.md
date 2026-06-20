# Task 3: Multimodal Housing Price Prediction

## Objective

Predict housing prices by combining tabular housing data with house images using a multimodal deep learning model.

---

## Dataset

### Housing Sales Dataset + House Images

Dataset:
House Prices and Images – SoCal

https://www.kaggle.com/datasets/ted8080/house-prices-and-images-socal

Dataset Contents

- House images
- Property information
- Sale price

Target Variable

```
price
```

Features

- Bedrooms
- Bathrooms
- Square Footage
- Street
- City
- House Images

---

## Technologies Used

- Python
- TensorFlow / Keras
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

---

## Project Workflow

### 1. Data Loading

Load housing CSV and corresponding house images.

### 2. Data Preprocessing

- Handle missing values
- Encode categorical variables
- Scale numerical features

### 3. Image Feature Extraction

Use a pretrained MobileNetV2 CNN to extract image embeddings.

### 4. Feature Fusion

Combine image features with tabular features.

### 5. Regression Model

Train a neural network to predict housing prices.

### 6. Model Evaluation

Metrics:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

### 7. Model Saving

Save trained multimodal model.

---

## Project Structure

Task3/
│
├── task3_multimodal_house_prediction.ipynb
├── task3.py
├── README.md
├── requirements.txt
├── socal2.csv
└── socal_pics/

---

## Installation

```bash
pip install tensorflow pandas numpy matplotlib pillow scikit-learn
```

---

## Run

```bash
python task3.py
```

or

```
task3_multimodal_house_prediction.ipynb
```

---

## Model Architecture

Tabular Features

↓

Dense Layers

↓

Feature Fusion

↓

MobileNetV2 Image Features

↓

Regression Head

↓

Predicted House Price

---

## Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

---

## Output

- Predicted house prices
- Trained multimodal model
- Training loss graph
- MAE
- RMSE

---

## Skills Learned

- Multimodal Machine Learning
- Convolutional Neural Networks (CNNs)
- Transfer Learning
- Feature Fusion
- Regression Modeling
- Deep Learning with TensorFlow