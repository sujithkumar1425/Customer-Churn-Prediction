# Customer Churn Prediction

Which telecom customers are likely to leave, and how many would a retention team need to contact to reach them? This project compares Logistic Regression and Random Forest on the IBM Telco Customer Churn dataset.

**Logistic Regression identified 293 of 374 customers who churned** in the test split. It caught 53 more churners than Random Forest, but also flagged 103 more customers who stayed.

[Explore the notebook](notebook/Customer_Churn_Prediction_Complete.ipynb) · [Run locally](#run-locally) · [Review the findings](#customer-patterns)

## Model results

The test split contains 1,409 customers. Precision, recall and F1 refer to the positive class, `Churn = Yes`.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
| --- | ---: | ---: | ---: | ---: | ---: |
| Logistic Regression | 73.81% | 50.43% | **78.34%** | **0.6136** | **0.8416** |
| Random Forest | **77.36%** | **56.47%** | 64.17% | 0.6008 | 0.8336 |

The notebook selected **Logistic Regression** because it had the highest ROC-AUC. At the default classification threshold, it flagged 581 customers, of whom 293 churned. Random Forest flagged 425, of whom 240 churned. A team with limited outreach capacity might prefer the smaller list. The better choice depends on the cost of contacting a customer and the value of preventing churn.

**Evaluation limit.** The same test split was used to choose the model and report its performance. These results are exploratory. A follow-up evaluation should compare models with stratified cross-validation on the training data and reserve a fresh test set for the final estimate.

## Customer patterns

The dataset contains 7,043 customers and 21 columns. Overall, 1,869 customers churned (26.54%) and 5,174 stayed (73.46%).

| Contract | Churn rate within the group |
| --- | ---: |
| Month-to-month | 42.71% |
| One year | 11.27% |
| Two years | 2.83% |

Customers who churned had a median tenure of **10 months**, compared with **38 months** for those who stayed. Their average monthly charges were also higher (74.44 versus 61.27). These patterns suggest investigating early customer experiences and month-to-month contracts. The data alone cannot establish whether changing a contract would prevent churn.

## How the notebook works

```mermaid
flowchart LR
    A[Clean and inspect data] --> B[Stratified 80/20 split]
    B --> C[Fit preprocessing on training data]
    C --> D[Logistic Regression]
    C --> E[Random Forest]
    D --> F[Compare predictions]
    E --> F
    F --> G[Save and reload the selected pipeline]
```

1. **Clean the data.** Convert `TotalCharges` to numeric. All 11 blank entries belonged to customers with zero months of tenure, so the notebook sets those values to zero.
2. **Prepare the split.** Encode churn as 1 and retention as 0. Exclude `customerID` and the target, leaving 19 predictors. Stratification preserves the class balance across 5,634 training rows and 1,409 test rows with a random seed of 42.
3. **Fit the pipelines.** Use median imputation and standardization for four numerical features. Use most-frequent imputation and one-hot encoding for 15 categorical features. Both classifiers use balanced class weights.
4. **Evaluate and save.** Compare classification reports, confusion matrices and ROC curves. Save the fitted preprocessing steps and classifier together with Joblib, then reload the pipeline and check a sample prediction.

## Run locally

### Project structure

```text
Customer-Churn-Prediction/
├── dataset/
│   └── Telco-Customer-Churn.csv
├── notebook/
│   ├── Customer_Churn_Prediction_Complete.ipynb
│   └── models/
│       └── customer_churn_pipeline.joblib
├── README.md
├── requirements.txt
└── .gitignore
```

### Windows setup

Clone the repository or open the downloaded project folder in PowerShell.

```powershell
git clone https://github.com/sujithkumar1425/Customer-Churn-Prediction.git
Set-Location Customer-Churn-Prediction
```

Check that the IBM Telco Customer Churn CSV is present at `dataset/Telco-Customer-Churn.csv`. From the project root, create a virtual environment and launch Jupyter.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m notebook
```

Open `notebook/Customer_Churn_Prediction_Complete.ipynb` in Jupyter. Restart the kernel and run all cells in order. The kernel should run inside `notebook/` so the relative path `../dataset/Telco-Customer-Churn.csv` resolves correctly.

The notebook generates `customer_churn_pipeline.joblib` inside `notebook/models/` by default. If a root-level `models/` directory already exists, the notebook writes there instead. New records need the same 19 input columns with numeric `TotalCharges`. Only load Joblib files from trusted sources.

### Tools

Python, Jupyter Notebook, pandas, NumPy, Matplotlib, Seaborn, scikit-learn and Joblib. The dependencies are listed in [requirements.txt](requirements.txt). Package versions are unpinned, so results may vary across environments.

## Next steps

- Compare models with cross-validation and evaluate the selected pipeline on new data.
- Choose a decision threshold using outreach costs and the team's contact capacity.
- Check probability calibration before using model scores as individual risk estimates.
- Build a Streamlit interface for exploring predictions.

## Author

**Sujith Kumar**  
Integrated M.Sc. in Computational Statistics and Data Analytics, VIT Vellore  
[GitHub](https://github.com/sujithkumar1425) · [LinkedIn](https://www.linkedin.com/in/sujith-kumar-k-l-87bb8728a/)
