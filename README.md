# End-to-End NLP Pipeline: Transformer Fine-Tuning for Sequence Classification

## Overview

This project demonstrates an end-to-end Natural Language Processing (NLP) pipeline using Hugging Face Transformers for sequence classification. It consists of two practical tasks:

- **Part 1:** Fine-tuning DistilBERT on the AG News benchmark dataset.
- **Part 2:** Fine-tuning DistilBERT on a custom Wikipedia dataset created from a large-scale Wikipedia corpus stored in Apache Parquet format.

The project covers data preprocessing, tokenization, transformer fine-tuning, model evaluation, and comparative performance analysis.

---

## Project Objectives

- Build an end-to-end NLP pipeline for text classification.
- Fine-tune a pre-trained transformer model (DistilBERT).
- Compare performance on a benchmark dataset and a custom real-world dataset.
- Evaluate models using standard classification metrics.

---

## Datasets

### Part 1 – AG News Dataset

- Dataset: AG News
- Task: Multi-class news classification
- Classes:
  - World
  - Sports
  - Business
  - Sci/Tech

### Part 2 – Wikipedia Dataset

- Source: Wikipedia corpus
- Format: Apache Parquet
- Size: Approximately 1.5 GB
- Task: Multi-class topic classification
- Classes:
  - Science
  - Sports
  - History
  - Technology

The Wikipedia dataset was converted to Apache Parquet format for efficient storage and processing. Labels were generated using keyword-based rules.

---

## Model

- DistilBERT
- Hugging Face Transformers
- PyTorch
- Hugging Face Trainer API

---

## Workflow

```
Raw Text
      │
      ▼
Text Preprocessing
      │
      ▼
Tokenization
      │
      ▼
DistilBERT Fine-Tuning
      │
      ▼
Model Evaluation
      │
      ▼
Prediction
```

---

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- Apache Parquet
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

---

# Results

## Part 1 – AG News

| Metric | Value |
|---------|------:|
| Accuracy | **92.05%** |
| F1 Score | **92.05%** |

### Confusion Matrix

![AG News](images/agnews_confusion_matrix.jpg)

---

## Part 2 – Wikipedia

| Metric | Value |
|---------|------:|
| Accuracy | **81.03%** |
| F1 Score | **80.86%** |

### Confusion Matrix

![Wikipedia](images/wikipedia_confusion_matrix.jpg)

---

## Performance Comparison

| Feature | AG News | Wikipedia |
|----------|---------|------------|
| Dataset | AG News | Wikipedia Corpus |
| Model | DistilBERT | DistilBERT |
| Accuracy | 92.05% | 81.03% |
| F1 Score | 92.05% | 80.86% |
| Labels | Human Annotated | Keyword-based |
| Difficulty | Moderate | High |

The AG News dataset achieved higher performance due to its clean, human-annotated labels. The Wikipedia dataset was more challenging because it contains longer documents, automatically generated labels, and overlapping topics.

---

## Repository Structure

```
Practical-NLP-Pipeline/
│
├── images/
├── notebooks/
├── report/
├── README.md
└── requirements.txt
```

---

## Report

A detailed report discussing the experiments, confusion matrices, model comparison, and observations is available in the **report/** directory.

---

## Future Improvements

- Improve the Wikipedia labeling strategy.
- Experiment with larger transformer models such as BERT and RoBERTa.
- Perform hyperparameter tuning.
- Build an interactive Streamlit application for inference.
- Deploy the trained model for real-time predictions.

---

## Author

**Rajat Kumar**

M.Sc. Mathematics | Professional Master's in Data Science & AI

Interested in Machine Learning, Natural Language Processing, and Artificial Intelligence.
