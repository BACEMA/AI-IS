# Lab 3 - KNN, SVM and MLP for Network Intrusion Detection

Binary classification (Normal vs Attack) on UNSW-NB15.

- **Notebook:** `CHAIKHOUKH_lab.ipynb`
- **Models:** KNN, linear and RBF SVM, MLP
- **Pipeline:** leakage-free preprocessing (stratified 80/20 split first, fold-local log1p, scaling, one-hot encoding)
- **Dataset:** UNSW-NB15 (not included; download from the official source, UNSW Canberra)
- **Run on:** Kaggle, with the UNSW-NB15 dataset added as input

Tuning notes: KNN, RBF-SVM and MLP hyperparameters were tuned on stratified subsamples of the training set (documented in the notebook); final models are refitted on the full training set and evaluated once on the held-out test set.
