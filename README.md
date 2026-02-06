# Milk Quality Prediction System

## Project Overview
In industrial food processing, maintaining consistent quality is critical. This project utilizes **Machine Learning (Random Forest)** to automate the quality assurance process. By analyzing sensor data (pH, Temperature, Turbidity), the model predicts the quality grade of milk samples (Low, Medium, High).

* **Critical Control Points (CCPs):** The analysis confirmed that **pH** and **Temperature** are the most significant factors affecting milk stability, aligning with standard HACCP principles.
* **Reliability:** Implemented **5-Fold Cross-Validation** to ensure the model is robust and suitable for varying production batches.

## Key Results
* **Accuracy:** Achieved ~99% prediction accuracy on the test set.
* **Confusion Matrix:** The model successfully minimizes "False Positives" (classifying bad milk as good), which is crucial for food safety.

<img width="961" height="789" alt="corelation" src="https://github.com/user-attachments/assets/48d05b3b-8752-4858-b9d4-5e9303817c62" />
*(Pearson Correlation showing the relationship between pH, Temperature, and Quality Grade)*

## Tech Stack
* **Language:** Python
* **Libraries:** Pandas (Data Handling), Scikit-Learn (Modeling), Seaborn (Visualization).
* **Model:** Random Forest Classifier (Multiclass).
