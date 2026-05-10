# Appendix: Notebook Usage and Execution Guide

The file `Thesis_GNN_Notebook.ipynb` contains the complete implementation workflow of the proposed research methodology for supply chain disruption prediction using Graph Neural Networks (GNNs). The notebook includes all stages of the experimental pipeline, including data preprocessing, feature engineering, graph construction, temporal data handling, baseline model implementation, GNN model training, and performance evaluation.

The notebook is structured in a modular manner using clearly defined headings and subheadings to improve readability and reproducibility of the research work. Each section represents a distinct stage of the experimental process and can be executed independently or sequentially.

---

## Purpose of the Notebook

The notebook was developed to:

- Preprocess and transform supply chain datasets
- Construct temporal graph representations
- Train and evaluate machine learning and graph-based models
- Compare baseline models with the proposed GNN framework
- Analyze disruption prediction performance using multiple evaluation metrics

---

## Software and Libraries Required

The notebook is implemented in Python and can be executed using:

- Jupyter Notebook
- JupyterLab
- Google Colab
- VS Code with Jupyter Extension

### Required Python Libraries

- `pandas`
- `numpy`
- `scikit-learn`
- `matplotlib`
- `networkx`
- `torch`
- `torch-geometric`
- `xgboost`
- `lightgbm`

---

## How to Run the Notebook

1. Install all required Python dependencies.
2. Open the file `Thesis_GNN_Notebook.ipynb` in a Jupyter environment.
3. Update dataset file paths if necessary.
4. Execute the notebook cells sequentially from top to bottom.
5. Ensure that all datasets are available in the specified directories before execution.

---

## Execution Flow

The notebook follows the following execution sequence:

1. Dataset Loading
2. Data Cleaning and Preprocessing
3. Feature Engineering
4. Temporal Graph Construction
5. Graph Snapshot Creation
6. Baseline Model Training
7. GNN Model Development
8. Model Evaluation and Comparison
9. Result Analysis and Visualization

---

## Output Generated

The notebook generates:

- Processed datasets
- Graph representations
- Trained machine learning models
- Evaluation metrics
- Comparative performance analysis
- Visualization plots and result summaries

---

## Reproducibility

The notebook has been designed to support reproducibility of experimental results. Random seeds and structured execution steps are used wherever applicable to ensure consistency across multiple runs.

---

# Hierarchical Structure of the Notebook

```text
Thesis_GNN_Notebook.ipynb
│
├── 1. Dataset Loading
│   ├── Define Root Paths
│   └── Load Secondary Dataset
│
├── 2. Primary Dataset: Edges, Nodes, Temporal
│   ├── Edge Data Preprocess
│   ├── Node Data Preprocess
│   ├── Temporal Data Preprocess
│   ├── Data Handling
│   ├── Feature Engineering Based on Dataset
│   │   └── Statistical Feature Justification
│
├── 3. Graph Construction
│   ├── Temporal Data Mapping
│   ├── Graph Snapshot Creation
│   ├── Step 7 — Sanity Check
│   └── Step 8 — GNN Model Function
│
├── 4. Baseline Model Evaluation
│   ├── Step for Temporal Model of Data Conversion
│   ├── Model Comparison
│   ├── Step for Flattened Method of Data Conversion
│   ├── Logistic Regression
│   ├── Random Forest
│   ├── XGBoost
│   └── LightGBM
│
├── 5. Evaluation Among Models
│   └── Model Testing
│
├── 6. Integrate FMCG Dataset into Temporal Features
│   ├── Secondary Dataset: FMCG Batch Dataset
│   ├── Data Preparation
│   ├── Feature Engineering Stage for FMCG Dataset
│   ├── Training the Model
│   └── Apply Proposed Model: GNN
│
└── 7. Conclusion / Closing
    └── Thank You
```
