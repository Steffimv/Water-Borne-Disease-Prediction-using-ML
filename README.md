# Water-Borne Disease Prediction using ML
Predict the potability of water sources (safe or unsafe) using machine learning models based on chemical and microbial water quality parameters.
---
## Dataset
- **Source:** Kaggle – India Water Quality Dataset (combined from multiple sources)  
- **Samples:** 1,987  
- **Features:** Chemical and microbial water quality attributes including Temperature, Dissolved Oxygen, pH, Conductivity, B.O.D., Nitrate/Nitrite, Fecal Coliform, Total Coliform mean  
- **Target Variable:** Potability (0 = Not Potable, 1 = Potable)  
> Note: Only 27 samples are potable, creating a highly imbalanced dataset.
---
## Machine Learning Models
- Decision Tree Classifier  
- Random Forest Classifier  
- XGBoost Classifier  
- Logistic Regression  
- Support Vector Machine (SVM)
---
## Features
- Handles class imbalance with stratified splits  
- Feature scaling using `StandardScaler`  
- Evaluation using Accuracy, Precision, Recall, F1-score, AUC-ROC  
- Visualizations: Confusion Matrix, ROC Curve, Feature Importance
---
## Results
- The Decision Tree model achieved the best balance between accuracy and interpretability.
- The most influential features were Conductivity, Fecal Coliform, Total Coliform, pH, and B.O.D.
- The model’s near perfect performance indicated a potential risk of overfitting, caused by the dataset’s extreme class imbalance (approximately 1.4% potable samples).
- This result reveals both a methodological challenge and an environmental concern.
- It shows that only a small fraction of Indian water sources currently meet the WHO and BIS potability standards.
---
## Tools and Technologies
- **Language:** Python 3.8+  
- **Libraries:** Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib, Seaborn  
- **Environment:** Jupyter Notebook, Google Colab  
- **Version Control:** Git / GitHub  
---
## Future Scope
- Address class imbalance with oversampling (SMOTE)  
- Collect more potable water samples  
- Incorporate IoT real-time sensor data  
- Experiment with deep learning models
