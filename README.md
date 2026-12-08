# Decision Tree Classification

A decision tree that classifies customer purchase decisions by splitting observations according to age and estimated salary. Entropy is used to select splits, and decision-region plots show how the tree partitions the feature space.

## Data and evaluation

The `Social_Network_Ads.csv` dataset contains 400 observations, split into 300 training and 100 test records. The target is `Purchased` (0 or 1).

The script reports accuracy, error rate, class-0 precision and recall, and ten-fold cross-validation accuracy. Training and test decision regions are plotted with Matplotlib.

## Usage

```bash
python -m pip install numpy pandas matplotlib scikit-learn
cd "decision trees"
python "Decision Tree Classifier.py"
```

*June 2022 | Machine learning fundamentals. The historical code standardises features before the split, so its evaluation is exploratory rather than an independent performance estimate.*
