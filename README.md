# Fake News Detection using Machine Learning

A machine learning project to detect fake news articles using multiple classifiers and TF-IDF text vectorization.

## 📋 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Dataset](#dataset)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Usage](#usage)
- [Model Performance](#model-performance)
- [Results and Visualizations](#results-and-visualizations)
- [How It Works](#how-it-works)
- [Future Improvements](#future-improvements)
- [License](#license)

## 🎯 Overview

This project implements a fake news detection system using supervised machine learning. It trains four different classification models on a dataset of real and fake news articles and evaluates their performance on unseen test data.

**Goal:** Classify news articles as either **Fake News (0)** or **Not Fake News (1)** based on their text content.

## ✨ Features

- **Multi-Model Approach**: Compares four classifiers for robustness
  - Logistic Regression
  - Decision Tree Classifier
  - Gradient Boosting Classifier
  - Random Forest Classifier
- **Text Preprocessing**: Removes URLs, punctuation, digits, and noise
- **TF-IDF Vectorization**: Converts text to numeric features
- **Train-Test Split**: 75% training, 25% testing
- **Comprehensive Evaluation**: Accuracy, precision, recall, and F1-scores
- **Interactive Testing**: Manual input for real-time predictions

## 📊 Dataset

### Data Source
- **Fake.csv**: ~23,471 fake news articles
- **True.csv**: ~21,407 real news articles
- **Total**: ~44,878 news samples

### Columns
- `title`: Article headline
- `text`: Article body (used for classification)
- `subject`: News category
- `date`: Publication date
- `class`: Label (0=Fake, 1=Real)

The notebook reserves 10 samples from each class for manual testing.

## 🚀 Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)
- Virtual environment (recommended)

### Setup Steps

1. **Clone or navigate to the project directory**:
   ```bash
   cd "d:\VS CODE\Fake News Detection\Fake-News-Detection"
   ```

2. **Create and activate a virtual environment**:
   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

3. **Install required packages**:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn notebook
   ```
   
   Or install from `requirements.txt` (if available):
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook**:
   ```bash
   jupyter notebook
   ```
   Then open `Fake News Detection using machine learning.ipynb`

## 📁 Project Structure

```
Fake-News-Detection/
├── Fake News Detection using machine learning.ipynb  # Main notebook
├── Fake.csv                                          # Fake news dataset
├── True.csv                                          # Real news dataset
├── images/                                           # Project visualizations
│   ├── Screenshot 2025-11-25 070951.png
│   ├── Screenshot 2025-11-25 071045.png
│   ├── Screenshot 2025-11-25 071225.png
│   ├── Screenshot 2025-11-25 071417.png
│   └── Screenshot 2025-11-25 071502.png
├── Datasets/                                         # Additional datasets (if any)
├── README.md                                         # This file
├── LICENSE                                           # Project license
├── CODE_OF_CONDUCT.md                               # Community guidelines
└── venv/                                             # Virtual environment
```

## 💻 Usage

### Running the Notebook

1. Open the Jupyter notebook in your browser.
2. Run cells sequentially from top to bottom:
   - **Imports**: Load required libraries
   - **Data Loading**: Read Fake.csv and True.csv
   - **Data Preprocessing**: Clean and prepare text
   - **Model Training**: Train four classifiers
   - **Evaluation**: View performance metrics
   - **Manual Testing**: Test with custom news text

### Testing with Custom Input

After running all training cells, use the manual testing cells:

```python
news = str(input("Enter a news article: "))
manual_testing(news)
```

**Output Example**:
```
LR Prediction: Fake News
DT Prediction: Fake News
GBC Prediction: Fake News
RFC Prediction: Fake News
```

## 📈 Model Performance

All four models achieved **~99% accuracy** on the test set:

| Model | Accuracy | Precision (Fake) | Recall (Fake) | F1-Score |
|-------|----------|------------------|---------------|----------|
| Logistic Regression | 99% | 0.99 | 0.99 | 0.99 |
| Decision Tree | 99.58% | 0.99 | 1.00 | 0.99 |
| Gradient Boosting | 99%+ | 1.00 | 0.99 | 1.00 |
| Random Forest | 99.13% | 0.99 | 0.99 | 0.99 |

**Key Insight**: All models perform similarly well, suggesting the cleaned text features are highly discriminative between fake and real news.

## 🖼️ Results and Visualizations

### Sample Screenshots

#### 1. Data Loading and Preview
![Data Preview](images/Screenshot%202025-11-25%20070951.png)
*First 5 rows of fake news dataset showing structure and columns*

#### 2. Data Preparation
![Data Preparation](images/Screenshot%202025-11-25%20071045.png)
*Dataset shapes and preprocessing steps*

#### 3. Model Training Progress
![Model Training](images/Screenshot%202025-11-25%20071225.png)
*Training of classifiers on vectorized text data*

#### 4. Evaluation Metrics
![Evaluation Metrics](images/Screenshot%202025-11-25%20071417.png)
*Classification reports showing precision, recall, and F1-scores*

#### 5. Manual Testing Results
![Manual Testing](images/Screenshot%202025-11-25%20071502.png)
*Interactive predictions on sample news articles*

## 🔧 How It Works

### 1. **Data Loading & Labeling**
   - Load two CSV files (fake and real news)
   - Assign labels: 0 for fake, 1 for real
   - Merge into single dataset

### 2. **Data Preprocessing**
   - Remove bracketed text and URLs
   - Convert to lowercase
   - Remove punctuation and special characters
   - Remove words containing digits
   - Clean HTML tags

### 3. **Feature Extraction (TF-IDF)**
   - Convert cleaned text to numeric vectors
   - TF-IDF (Term Frequency-Inverse Document Frequency) weights important words
   - Creates sparse feature matrix for training

### 4. **Train-Test Split**
   - 75% for training models
   - 25% held-out for unbiased evaluation

### 5. **Model Training**
   - Train four different classifiers:
     - **Logistic Regression**: Fast, linear decision boundary
     - **Decision Tree**: Tree-based decisions, interpretable
     - **Gradient Boosting**: Ensemble of trees, sequential improvement
     - **Random Forest**: Parallel ensemble, robust to overfitting

### 6. **Evaluation**
   - Calculate accuracy, precision, recall, F1-score
   - Use classification_report for detailed metrics
   - Compare model performances

### 7. **Prediction**
   - Apply same preprocessing to new text
   - Transform with trained vectorizer
   - Get predictions from all four models
   - Output human-readable labels

## 🔮 Future Improvements

- [ ] **Save Models**: Use `joblib` to persist trained models and vectorizer
- [ ] **Pipeline Refactoring**: Encapsulate preprocessing + vectorization + model
- [ ] **Advanced Preprocessing**: 
  - Stop word removal
  - Lemmatization / Stemming
  - N-gram features
- [ ] **Deep Learning**: Use LSTM/Transformers for better feature learning
- [ ] **Hyperparameter Tuning**: `GridSearchCV` for optimal model parameters
- [ ] **Cross-Validation**: More robust evaluation with k-fold CV
- [ ] **API/Web Interface**: Deploy as REST API or web application
- [ ] **Performance Visualization**: Confusion matrices, ROC curves
- [ ] **Handle Imbalanced Classes**: SMOTE resampling if needed
- [ ] **Feature Importance**: Identify most discriminative words

## 📝 Common Issues & Fixes

### Issue: `NameError: name 'LogisticRegression' is not defined`
**Fix**: Make sure to run the import cell before using any model class.

### Issue: `SettingWithCopyWarning` when assigning classes
**Fix**: Use `.loc` for safer assignment:
```python
data_fake_manual_testing.loc[:, 'class'] = 0
```

### Issue: Models take a long time to train
**Fix**: This is normal for large datasets. GradientBoosting and RandomForest are slower. Consider reducing dataset size for faster experimentation.

### Issue: `FileNotFoundError` when loading CSV files
**Fix**: Ensure Fake.csv and True.csv are in the same directory as the notebook.

## 📚 Resources

- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Pandas Documentation](https://pandas.pydata.org/)
- [TF-IDF Explanation](https://en.wikipedia.org/wiki/Tf%E2%80%93idf)
- [Fake News Detection Research](https://arxiv.org/search/?query=fake+news+detection)

## 👥 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

## 📄 License

This project is licensed under the terms specified in the LICENSE file.

## 📞 Support

For issues, questions, or suggestions:
- Open an issue on the project repository
- Check existing discussions and documentation
- Review the CODE_OF_CONDUCT.md for community guidelines

---

**Last Updated**: November 25, 2025

**Status**: ✅ All models trained and evaluated successfully with ~99% accuracy on test set.
