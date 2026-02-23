Student Name: Dheerendra todeti 
Student id : 700781633
Course: CS5760 – Natural Language Processing
Semester: Spring 2026

------------------------------------------------------------

OVERVIEW

This repository contains the programming solutions for Homework 2.

The implementation includes:

1. Bigram Language Model (Maximum Likelihood Estimation)
2. Sentence Probability Computation
3. Confusion Matrix Evaluation Metrics:
   - Per-class Precision
   - Per-class Recall
   - Macro-averaged Precision & Recall
   - Micro-averaged Precision & Recall

All implementations use pure Python (no external libraries required).

------------------------------------------------------------

PART I – EVALUATION METRICS

The confusion matrix for three classes (Cat, Dog, Rabbit) is implemented using a 2D list.

The program computes:
- True Positives (TP)
- False Positives (FP)
- False Negatives (FN)
- Precision per class
- Recall per class
- Macro averages
- Micro averages

No external libraries such as NumPy are used to ensure compatibility in restricted environments.

------------------------------------------------------------

PART II – BIGRAM LANGUAGE MODEL

Training Corpus:

<s> I love NLP </s>
<s> I love deep learning </s>
<s> deep learning is fun </s>

The program:

1. Computes unigram counts
2. Computes bigram counts
3. Estimates bigram probabilities using MLE
4. Calculates probability of a given sentence
5. Compares:
   - <s> I love NLP </s>
   - <s> I love deep learning </s>
6. Prints which sentence the model prefers and why

------------------------------------------------------------

HOW TO RUN

Option 1 – Python Script:
    python homework2.py

Option 2 – Jupyter Notebook:
    1. Open terminal
    2. Run: jupyter notebook
    3. Open the notebook file
    4. Click “Run All”

------------------------------------------------------------

NOTES

- Maximum Likelihood Estimation (MLE) is used.
- Smoothing is applied only where required in written calculations.
- Results match manual calculations provided in the assignment.

------------------------------------------------------------


