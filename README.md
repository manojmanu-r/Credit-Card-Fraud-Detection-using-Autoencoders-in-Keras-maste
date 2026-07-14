# 💳 Credit Card Fraud Detection using Autoencoders

## 📌 Project Overview

This project uses **Deep Learning Autoencoders** to detect fraudulent credit card transactions. Since fraudulent transactions are extremely rare compared to legitimate ones, the project treats fraud detection as an **anomaly detection problem**.

The Autoencoder learns the normal transaction patterns and identifies transactions with high reconstruction error as potential fraud cases.

---

# 🎯 Objectives

- Detect fraudulent credit card transactions.
- Learn normal transaction behavior using Autoencoders.
- Identify anomalies through reconstruction error.
- Evaluate model performance using classification metrics.

---

# 📂 Dataset

The project uses the **Credit Card Fraud Detection Dataset**, which contains anonymized transaction records.

### Dataset Features

- Time
- Amount
- Principal Components (V1 – V28)
- Class

### Target Variable

**Class**

- 0 → Legitimate Transaction
- 1 → Fraudulent Transaction

---

# 🛠 Technologies Used

- Python
- TensorFlow
- Keras
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

# 🤖 Machine Learning Workflow

1. Data Collection
2. Data Cleaning
3. Feature Scaling
4. Train Autoencoder
5. Calculate Reconstruction Error
6. Detect Anomalies
7. Model Evaluation

---

# 🧠 Model

The project uses an **Autoencoder Neural Network** consisting of:

- Encoder
- Latent Space
- Decoder

The Autoencoder is trained only on normal transactions and reconstructs them with low error.

Fraudulent transactions typically produce a higher reconstruction error, making them easier to identify.

---

# 📊 Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix

---

# 📈 Results

The Autoencoder successfully distinguishes between legitimate and fraudulent transactions by analyzing reconstruction errors.

The project demonstrates how anomaly detection can effectively identify fraudulent financial activities.

---

# 📁 Project Structure

```
Credit-Card-Fraud-Detection/
│
├── Credit_Card_Fraud_Detection.ipynb
├── creditcard.csv
├── README.md
├── requirements.txt
├── LICENSE
├── .gitignore
└── images/
```

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/Credit-Card-Fraud-Detection.git
```

Navigate to the project

```bash
cd Credit-Card-Fraud-Detection
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Run all notebook cells.

---

# 📷 Visualizations

The project includes:

- Loss Curve
- Reconstruction Error Distribution
- ROC Curve
- Precision-Recall Curve
- Confusion Matrix

---

# 📚 Skills Demonstrated

- Deep Learning
- Autoencoders
- Anomaly Detection
- Fraud Detection
- Neural Networks
- Data Preprocessing
- Model Evaluation
- Python Programming

---

# 💡 Future Improvements

- Hyperparameter tuning
- Deploy the model using Streamlit
- Real-time fraud detection API
- Compare with Isolation Forest and XGBoost
- Improve fraud detection using ensemble methods

---

# 👨‍💻 Author

**Manoj Ravikumarswamy**

MSc Data Science & Business Analysis

EDC Paris Business School

---

# 📄 License

This project is licensed under the MIT License.

---

# 🙏 Acknowledgements

This project demonstrates the application of Deep Learning and Autoencoders for anomaly detection in financial transactions. It was developed as part of my Machine Learning portfolio to showcase practical fraud detection techniques using neural networks.