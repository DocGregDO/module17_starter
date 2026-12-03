# Comparing classifiers for bank marketing

A Portuguese bank wants to know whom to call first about a term deposit. This project compares logistic regression, k-nearest neighbors, a decision tree, and a support vector machine using seven client characteristics available before a call. The analysis uses 41,188 historical contact records, of which 4,640 resulted in subscriptions. [Open the completed Jupyter notebook](prompt_III.ipynb).

## Findings

- **A ranked list concentrated subscribers.** With a budget of 824 calls, the tuned tree's list included 228 historical subscribers (27.67%). A random list of the same size would average about 93 (11.26%). The ranked list reached about one quarter of the 928 subscribers in the test set.
- **Accuracy hid missed opportunities.** Logistic regression achieved 88.74% test accuracy while identifying zero subscribers at its default cutoff. Its scores still helped rank contacts. For that reason, the analysis evaluates both average precision and how many subscribers appear in a fixed-size list.
- **The choice between the two leading models was close.** K-nearest neighbors placed 225 subscribers on its list, three fewer than the tree. When the tree was trained on earlier contacts and tested on later ones, its highest-ranked 10% subscribed at 1.48 times the later period's overall rate. On the random split, that ratio was 2.46.

## Recommendation

Pilot the ranked list against random selection with equal call budgets. Track subscriptions across everyone assigned to each group and record call costs. The historical results show that the tree can prioritize likely subscribers. The pilot would measure whether using that ranking generates enough additional subscriptions to justify the calls.

## Reproduce the analysis

Open the notebook from the project root in Jupyter with Python 3, pandas, seaborn, Matplotlib, SciPy, and scikit-learn installed. Select **Restart Kernel and Run All Cells**. The notebook loads the full CSV from the local `data/` directory and includes the executed results for readers who want to review them directly.

Moro, Cortez, and Rita's Bank Marketing dataset is included in two sizes. The notebook uses the full CSV for every reported result. The supplied 10% sample is available for quick exploration. [Data notes](data/bank-additional-names.txt) · [Campaign study](CRISP-DM-BANK.pdf).
