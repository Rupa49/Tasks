# AI & Machine Learning Internship: Learning Journey

A beginner-friendly collection of my Artificial Intelligence and Machine Learning tasks. It starts with the basics of AI, moves on to handling data with Python, then to building and comparing Machine Learning models, and finally to Deep Learning with neural networks.

**Author:** Rupa49 (GitHub)
**Tools:** Python, Jupyter Notebook, VS Code, NumPy, Pandas, Matplotlib, Scikit-learn, TensorFlow/Keras

---

## Progress

| Week | Topic | Status |
|------|-------|--------|
| 1 | AI Fundamentals and Python | Completed |
| 2 | Data Handling with Python | Completed |
| 3 | Machine Learning Basics | Completed |
| 4 | ML Algorithms and Model Evaluation | Completed |
| 5 | Deep Learning and Neural Networks | Completed |
| 6 | Coming soon | In progress |

---

## Week 1: Introduction to AI and Python

- **Task 1:** What AI is, ANI vs AGI vs ASI, AI vs ML vs Deep Learning, real-life uses, advantages and limitations
- **Task 2:** Set up Python, VS Code, Jupyter Notebook, NumPy and Pandas, and ran a first program
- **Task 3:** Python basics (variables, data types, user input, operators) with pass/fail, temperature conversion and age eligibility examples
- **Task 4:** Case study of the **Netflix Recommendation System** (input, processing, output, benefits)
- **Task 5:** A **rule-based chatbot** built with `if-elif` statements

## Week 2: Data Handling and Visualization

- **Task 1:** NumPy arrays, indexing, slicing, shape, math operations, `mean()`, `max()`, `min()`, `sum()`
- **Task 2:** Pandas DataFrames, loading CSV files, filtering rows, selecting columns, basic statistics
- **Task 3:** Data cleaning: missing values, duplicate rows and wrong data types, with before and after analysis
- **Task 4:** Matplotlib charts: bar, line, histogram and scatter plot
- **Task 5 (Mini Project):** Student performance analysis of 120 students

**Key findings:** average marks 47.37, 89 students passed and 31 failed, and study hours had a strong link with marks (correlation 0.85).

## Week 3: Machine Learning Basics

- **Task 1:** Report on ML fundamentals: features and labels, training and testing data, supervised vs unsupervised learning, classification vs regression
- **Task 2:** Dataset preparation: loading, checking, filling missing values, separating `X` and `y`
- **Task 3:** Train-test split (80/20) and feature scaling with `StandardScaler`
- **Task 4:** First ML model using **Logistic Regression**
- **Task 5 (Mini Project):** **Student Pass/Fail Predictor** with **85%** accuracy on 40 unseen test students

## Week 4: ML Algorithms and Model Evaluation

- **Task 1:** Report on Logistic Regression, Decision Tree, KNN and Linear Regression
- **Task 2:** Classification models on the **Breast Cancer Wisconsin** dataset (UCI)
- **Task 3:** **Linear Regression** to predict student final marks
- **Task 4:** Evaluation with accuracy, precision, recall, confusion matrix, MAE, MSE, RMSE and R2
- **Task 5 (Mini Project):** Student Pass/Fail prediction comparing three models

| Problem | Best model | Result |
|---------|-----------|--------|
| Breast cancer classification | Logistic Regression | 96.49% accuracy (Decision Tree 91.23%, KNN 95.61%) |
| Student marks regression | Linear Regression | R2 = 0.905, RMSE about 4 marks |
| Student Pass/Fail | Logistic Regression | 88.75% accuracy |

## Week 5: Deep Learning and Neural Networks

- **Task 1:** Report on neurons, layers, weights and bias, activation functions, epoch, loss and optimizer, with diagrams
- **Task 2:** A basic neural network with **TensorFlow/Keras** on the Iris dataset: Input(4) → Dense(8, ReLU) → Dense(8, ReLU) → Dense(3, Softmax), 139 parameters
- **Task 3:** Training vs validation accuracy and loss graphs over 100 epochs, with explanation
- **Task 4:** Test accuracy, actual vs predicted table, confusion matrix and analysis of wrong predictions
- **Task 5 (Mini Project):** **Handwritten digit recognition** with a neural network: Input(64) → Dense(128, ReLU) → Dense(64, ReLU) → Dense(10, Softmax), 17,226 parameters

| Model | Dataset | Test accuracy |
|-------|---------|---------------|
| Iris network | Iris (150 flowers) | 90.0% (3 of 30 wrong, all Versicolor vs Virginica) |
| Digit network | 1,797 handwritten digit images | 97.8% (8 of 360 wrong) |

The digit network showed mild over-fitting (training accuracy about 99.8% vs validation 95.8%). Neural networks start from random weights, so results can differ slightly between runs.

---

## Repository Structure

```
Tasks
├── README.md
├── requirements.txt
├── Week 1.pdf
├── week 2.pdf
├── Week2_Submission.zip
├── Week 3 - AI.zip
├── Week 4 - AI.zip
└── Week 5 - AI/
    ├── Task1_Deep_Learning_Report.pdf
    ├── Project_Report.pdf
    ├── Week5_DL_Project.ipynb
    ├── Iris.csv
    ├── Digits.csv
    ├── iris_nn.keras
    ├── digits_nn.keras
    ├── charts/
    ├── Screenshots/
    └── README.md
```

---

## Datasets

| Dataset | Used in | Source |
|---------|---------|--------|
| Breast Cancer Wisconsin (Diagnostic) | Week 4 | UCI Machine Learning Repository, via scikit-learn |
| Iris | Week 5, Tasks 2 to 4 | R. A. Fisher (1936), UCI Machine Learning Repository, via scikit-learn |
| Optical Recognition of Handwritten Digits | Week 5, Task 5 | UCI Machine Learning Repository, via scikit-learn |
| Student datasets (Weeks 2 to 4) | Analysis, regression and Pass/Fail prediction | Practice datasets created for learning (not real student data) |

---

## How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/Rupa49/Tasks.git
   cd Tasks
   ```

2. **Install the libraries**
   ```bash
   pip install -r requirements.txt
   ```

3. **Start Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

4. Open any `.ipynb` file and choose **Kernel, then Restart & Run All**.

   The notebooks load their CSV files by file name, so keep each notebook in the same folder as its dataset.

**Note for Week 5:** TensorFlow supports only certain Python versions. If `pip install tensorflow` fails, run the notebook in **Google Colab** (TensorFlow is already installed there): upload the notebook and the two CSV files, then choose Runtime, then Run all.

---

## Limitations

- The student datasets are small practice datasets, so those results show the workflow and not real-world conclusions.
- Results come from a single train/test split with small test sets, so accuracy can change with a different split. Cross-validation would give a more reliable estimate.
- The cancer model is for learning only and must never replace a doctor.

## What I Learned

- How AI, Machine Learning and Deep Learning relate to each other
- Working with data using NumPy and Pandas, and cleaning messy datasets
- Why data is split into training and testing sets, and why features are scaled
- How Logistic Regression, Decision Trees, KNN and Linear Regression work, and how to evaluate them
- How neural networks are built from layers, weights, biases and activation functions
- How to read accuracy and loss curves and spot over-fitting
- How to evaluate a network with a confusion matrix, and why it can be confidently wrong

---

*Made as part of my 6-week AI internship.*
