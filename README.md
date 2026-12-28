# Text classification with Weka: decision trees and support vector machines

University coursework that sorts news articles into business or entertainment. It asks two questions: which algorithm works better, and does TF-IDF weighting beat a simple word count?

## Results

Accuracy from 5-fold cross-validation on 400 articles (200 per class):

| Model | Word count | TF-IDF |
|---|---|---|
| J48 decision tree | [91.00%](CW1%20Data%20Mining/SVM%20and%20%20J48%20Model/word%20count%20j48%20fold%205.txt) | [90.75%](CW1%20Data%20Mining/SVM%20and%20%20J48%20Model/tf_idf%20j48%20fold%205.txt) |
| Support vector machine (SMO, RBF kernel) | [97.25%](CW1%20Data%20Mining/SVM%20and%20%20J48%20Model/word_count_SMO_c_1_g_001_f_5.txt) | [99.00%](CW1%20Data%20Mining/SVM%20and%20%20J48%20Model/tf_SMO_c_100_g_001_f_5.txt) |

Each figure links to the saved Weka output it comes from.

- **The support vector machine did better** on both versions of the data.
- **TF-IDF made little difference to the decision tree**, but the best overall result used it.
- **Tuning mattered for the support vector machine.** On TF-IDF with C = 100, raising gamma from 0.001 to 0.1 cut test accuracy from 99.3% to 50.7%.

## Method

1. Loaded 710 labelled text files into Weka.
2. Converted them to word features: lowercase, stop words removed, words stemmed (Lovins).
3. Built two datasets, one with word counts and one with TF-IDF weights.
4. Balanced the classes, reducing the data to 400 articles.
5. Tuned each model on a 66/34 train and test split, then checked it with 5-fold cross-validation.

## What is in this repository

| Folder | Contents |
|---|---|
| [Report](CW1%20Data%20Mining/Report) | The full write-up. Start with the [PDF](CW1%20Data%20Mining/Report/Text-classification-report.pdf). This copy was corrected after submission; its first page says what changed. |
| [Data](CW1%20Data%20Mining/Data) | The original text files (zip) and the two prepared Weka datasets (ARFF). |
| [SVM and J48 Model](CW1%20Data%20Mining/SVM%20and%20%20J48%20Model) | Saved Weka output for every model and setting tried. |

To repeat the work, open either ARFF file in Weka. There is no separate code to run.

## Tools

Weka (J48, SMO, StringToWordVector, SpreadSubsample), Excel
