# Ddos-classification
📌 Project Title: DDoS Attack Classification Using Machine Learning with CIC-DDoS-2019 Dataset
🔍 1. Introduction
In the modern internet landscape, Distributed Denial of Service (DDoS) attacks are among the most prevalent and damaging cyber threats. These attacks aim to disrupt the availability of targeted systems by overwhelming them with illegitimate traffic from multiple sources. Detecting and classifying these attacks promptly is crucial to ensure the security and reliability of services.

This project proposes an ML-based classification model to detect and classify DDoS attacks using the CIC-DDoS-2019 dataset, a comprehensive and realistic dataset developed by the Canadian Institute for Cybersecurity.

🎯 2. Objectives
To preprocess and analyze the CIC-DDoS-2019 dataset.

To build and evaluate machine learning models for DDoS attack classification.

To compare performance metrics of different ML algorithms.

To accurately detect different DDoS attack types.

📦 3. Dataset: CIC-DDoS-2019
The CIC-DDoS-2019 dataset consists of benign and DDoS attack traffic collected in a controlled environment. It includes diverse DDoS attack types such as:

HTTP Flood

UDP Flood

TCP SYN Flood

Port Scan

Slowloris

WebDDoS

and others

Features:

80+ traffic-based features (e.g., Flow Duration, Packet Length, Protocol, etc.)

Labelled data: BENIGN, DDoS-UDP, DDoS-SYN, DDoS-HTTP, etc.

🧹 4. Data Preprocessing
Steps followed:

Loaded CSV files and merged all attack types into a single DataFrame.

Removed nulls, duplicates, and non-informative features.

Label encoding of categorical fields (e.g., attack types).

Feature selection using correlation and variance threshold.

Train-test split (typically 80:20).

🤖 5. Machine Learning Models Used
We applied and compared the following ML algorithms:

Algorithm	Description
Random Forest	Ensemble method using decision trees
Logistic Regression	Linear classifier for binary/multiclass
K-Nearest Neighbors	Distance-based classifier
Support Vector Machine (SVM)	Works well with high-dimensional spaces
XGBoost	Gradient-boosted decision tree

📊 6. Evaluation Metrics
To assess model performance:

Accuracy

Precision

Recall

F1 Score

Confusion Matrix

ROC-AUC

⚙️ 7. Implementation Overview
Implemented in Python using:

pandas, numpy for data handling

matplotlib, seaborn for visualization

scikit-learn for ML modeling

xgboost for gradient boosting

📈 8. Results and Analysis
Random Forest and XGBoost gave the highest accuracy (>99%).

Feature importance analysis showed that Flow Duration, Packet Length Mean, and Protocol were strong predictors.

Multiclass classification was effective in distinguishing attack types.

Accuracy: 0.9999
F1 Score: 0.9999
Classification Report:
              precision    recall  f1-score   support

           0       1.00      1.00      1.00       835
           1       1.00      1.00      1.00      7795
           2       1.00      1.00      1.00      8066
           3       1.00      1.00      1.00      8028
           4       1.00      1.00      1.00      7598
           5       1.00      1.00      1.00      7940
           6       1.00      1.00      1.00      7982
           7       1.00      1.00      1.00      8049
           8       1.00      1.00      1.00      7963
           9       1.00      1.00      1.00      7994
          10       1.00      1.00      1.00      7913
          11       1.00      1.00      1.00      7820
          12       0.94      1.00      0.97        17

    accuracy                           1.00     88000
   macro avg       1.00      1.00      1.00     88000
weighted avg       1.00      1.00      1.00     88000


🧠 9. Conclusion
The project successfully demonstrates the capability of machine learning in classifying DDoS attacks with high accuracy. Ensemble models like Random Forest and XGBoost outperformed others due to their robustness and ability to handle non-linear data. This solution could be integrated into network monitoring systems for real-time DDoS detection.

🚀 10. Future Work
Integrate model with real-time packet capturing tools like Wireshark or Zeek.

Deploy model using Flask or FastAPI as a REST API.

Explore Deep Learning models like CNN or LSTM for time-series network flow analysis.

Use feature engineering techniques like PCA for dimensionality reduction.


