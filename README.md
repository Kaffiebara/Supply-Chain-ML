# 📦 E-Commerce Supply Chain: Late Delivery Risk Prediction

This project aims to build a Machine Learning Pipeline capable of predicting the Late Delivery Risk in E-Commerce supply chain operations. 

The predictive model is designed to help the company identify which orders are at risk of being delayed, enabling preventive actions to maintain customer satisfaction.

---

## 💾 Dataset
The dataset used in this project is too large to be uploaded directly to GitHub. You can download the dataset through one of the following links:
- [Download Dataset from Google Drive](https://drive.google.com/file/d/16ObZFrPc9D3U6vzJlIG3o6U652QJC_Rd/view?usp=sharing)
- [Original Dataset Source on Kaggle](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis)

Once downloaded, save the `DataCoSupplyChainDataset.csv` file in your Google Drive or adjust the path within the script accordingly.

---

## 📂 Repository Structure

This repository consists of two main notebooks that separate the exploratory analytics phase from the computational modeling phase:

*   **`01_eda.ipynb`**: Notebook for **Exploratory Data Analysis (EDA)**. It covers data loading, descriptive statistics, data type checks, and visualizations of the target variable distribution and key numerical attributes.
*   **`02_pipeline.ipynb`**: Notebook for the **Machine Learning Pipeline**. A clean and structured end-to-end script to process raw data into a predictive model, complete with evaluation metrics and Feature Importance diagnostics.

---

## 🛠️ Workflow (Machine Learning Pipeline)

The pipeline built in `02_pipeline.ipynb` incorporates the following industry best practices:

1.  **Data Cleaning & Feature Selection**: Removed 23 problematic columns containing Personally Identifiable Information (PII), redundant features, zero-variance features, and variables causing data leakage.
2.  **Missing Values Imputation**: Handled missing data by imputing the median (for numerical features) and the mode (for categorical features).
3.  **Rare Category Grouping**: Prevented the curse of dimensionality by grouping locations (*Customer City* & *Order City*) outside the top 100 into an 'Other' category.
4.  **Categorical Encoding**: Applied *Label Encoding* for high-cardinality features (>10 unique values) and *One-Hot Encoding* for the remaining categorical features.
5.  **Scaling & Normalization**: Implemented a comparative approach evaluating both *Min-Max Scaler* and *Z-Score Standardization*.
6.  **Modeling**: Trained a **Random Forest Classifier** algorithm with tuned hyperparameters to properly handle slightly imbalanced data.
7.  **Evaluation**: Assessed model performance using F1-Score, AUC-ROC, Accuracy, Precision, and Recall metrics.

---

## 📊 Model Results and Evaluation

Based on the comparison, normalization using either *Min-Max* or *Z-Score* yielded identical performance on the Random Forest model.

**Performance Metrics:**
*   **F1-Score**: ~0.69
*   **AUC-ROC**: ~0.80
*   **Accuracy**: ~0.71

**Key Drivers of Delay (Feature Importance):**
Model diagnostics revealed that the attributes most heavily influencing delivery delays are:
1.  *Days for shipment (scheduled)*
2.  *Shipping Mode* (particularly Standard Class)
3.  Geographic factors (*Latitude/Longitude*)

---

## 💻 How to Use This Repository

1.  Clone this repository to your local machine:
    ```bash
    git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
    ```
2.  Ensure you have the **DataCo Supply Chain Dataset**. If you are using Google Colab, adjust the `data_path` parameter in the `CONFIG` dictionary within the notebooks to point to your CSV file's location.
3.  Install the required Python libraries:
    ```bash
    pip install pandas numpy matplotlib seaborn scikit-learn
    ```
4.  Run `01_eda.ipynb` first to explore the data insights.
5.  Run `02_pipeline.ipynb` to train and evaluate the machine learning model.

---

## 🛠️ Technologies Used
*   **Language**: Python 3
*   **Data Manipulation**: Pandas, NumPy
*   **Machine Learning**: Scikit-Learn
*   **Data Visualization**: Matplotlib, Seaborn
*   **Environment**: Google Colab / Jupyter Notebook
