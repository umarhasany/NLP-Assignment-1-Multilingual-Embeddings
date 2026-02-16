# NLP Assignment 1: Multilingual Word Embeddings & Alignment

## Important: Execution Environment
**HIGHLY RECOMMENDED:** Please run this notebook on **Google Colab**.

This code was developed and tested exclusively on the **Google Colab** platform. Running it locally (especially on Windows) may cause errors due to reliance on Linux-specific system commands (e.g., `wget`, `unzip`) used for automated data downloading.

**Quick Start on Colab:**
1. Open [Google Colab](https://colab.research.google.com/).
2. Upload the `NLP_Assignment_1.ipynb` file.
3. Select **Runtime** > **Run all** (or press `Ctrl+F9`).

---

## Overview
This project explores and compares five different text embedding techniques (Sparse vs. Dense) across two languages (English and Spanish). It implements multilingual alignment using Procrustes Analysis and evaluates the quality of these embeddings on downstream tasks (Language Identification and Sentiment Analysis).

### Key Features
* **5 Embedding Models:** One-Hot, TF-IDF, Word2Vec, GloVe, and FastText.
* **Multilingual Alignment:** Procrustes Analysis (Linear Rotation) using the MUSE bilingual dictionary.
* **Visualizations:** PCA projections of aligned vector spaces.
* **Evaluation:** Cosine similarity for alignment and F1-scores for classification tasks.

---

## Included Files
| File Name | Description |
| :--- | :--- |
| `NLP_Assignment_1.ipynb` | The main Jupyter Notebook containing all code, analysis, and visualizations. |
| `README.md` | This document, explaining setup and execution instructions. |
| `Report.pdf` | Detailed written analysis of findings, metrics, and theoretical comparisons. |
| *(Auto-Downloaded)* | `spa.txt` (Dataset) and `en-es.txt` (Dictionary) will be downloaded automatically by the code. |

---

## Dataset & Tools

### 1. Dataset
* **Source:** [Tatoeba Project](https://tatoeba.org) (via `manythings.org`).
* **Languages:** English (Source) -> Spanish (Target).
* **Size:** Approximately 140,000 parallel sentence pairs.
* **Dictionary:** MUSE (Multilingual Unsupervised or Supervised Embeddings) English-Spanish ground truth dictionary for alignment.

### 2. Libraries & Dependencies
The notebook is self-contained. It includes setup commands that automatically install necessary missing packages.
* **Python Version:** 3.12.12 (Tested Environment)
* **Key Libraries:**
    * `gensim`: For training Word2Vec and FastText models.
    * `textblob`: For generating ground-truth sentiment labels.
    * `scikit-learn`: For PCA, Logistic Regression, and metrics (F1, Precision, Recall).
    * `numpy` & `pandas`: For data manipulation.
    * `matplotlib`: For visualizing embeddings.

---

## Instructions to Run

### Step 1: Open the Notebook
Upload `NLP_Assignment_1.ipynb` to Google Colab.

### Step 2: Run the Code
The notebook is designed to be run in a single execution flow. It is entirely self-contained.

1.  **Execute the Single Code Block:** The entire assignment logic (Data Download -> Preprocessing -> Modeling -> Visualization -> Evaluation) is consolidated into a single script within the notebook.
2.  **No Manual Intervention:** You do not need to upload data or install libraries manually. The script handles `pip install` and `wget` commands automatically at the start of execution.

**Estimated Runtime:** ~5-8 minutes (on standard CPU tier).

### Step 3: Review Outputs
* **Visualizations:** PCA plots for Word2Vec, GloVe, and FastText will appear inline as the code executes.
* **Metrics:** Precision, Recall, and F1-score tables for Downstream Tasks will be printed at the very end of the output log.

---

## Comparison Notes & Troubleshooting

### 1. "ConvergenceWarning" in Sklearn
You may see a warning: `ConvergenceWarning: lbfgs failed to converge...`.
* **Cause:** We are training a Logistic Regression model on high-dimensional data (e.g., GloVe vectors) with a fixed iteration limit to ensure the code runs quickly for grading.
* **Impact:** Negligible. The model still converges to a high accuracy (approx 85-98%), which is sufficient for the comparative analysis required by this assignment.

### 2. System Commands
The notebook uses `!wget` and `!unzip` to fetch data.
* If running **Locally on Windows**: You must manually download the dataset from [http://www.manythings.org/anki/spa-eng.zip](http://www.manythings.org/anki/spa-eng.zip), unzip it, and place `spa.txt` in the same directory as the notebook. Similarly, download the dictionary `en-es.txt`.
* **Fix:** Running on **Colab** avoids this entirely.

---

## Code Structure
The single code block is divided into 8 clear sections matching the assignment deliverables:
1.  **Setup & Installation:** Dependencies.
2.  **Dataset Preparation:** Downloading and loading Tatoeba data.
3.  **Preprocessing:** Tokenization and cleaning.
4.  **Embedding Generation:** Training 5 distinct models (Sparse & Dense).
5.  **Multilingual Alignment:** Computing Procrustes Rotation matrices.
6.  **Comparative Analysis:** Synonyms, Antonyms, Polysemy, OOV tests.
7.  **Visualization:** PCA plots of English vs. Spanish vector spaces.
8.  **Downstream Tasks:** Language ID & Sentiment Analysis Classifiers.