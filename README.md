# Decision Tree Classification

A decision tree divides customers into purchase and non-purchase groups using age and estimated salary. Entropy determines the splits, and the decision-region plots show how those splits partition the feature space.

## Data and evaluation

The included `Social_Network_Ads.csv` contains 400 records. Age and estimated salary are the inputs; `Purchased` is the binary target.

The data is split into 300 training and 100 test observations using a stratified split. The tree-based model operates directly on the numerical features without scaling. Ten-fold stratified cross-validation uses only the training set. The held-out test set is used to report accuracy, error rate, purchase-class precision and recall, and the confusion matrix.

## Usage

```bash
python -m pip install -r requirements.txt
python "decision trees/Decision Tree Classifier.py"
```

The scripts print evaluation metrics and display training and test decision regions in the original feature units.

Run `python -m unittest -v` to check the evaluation and plots.
