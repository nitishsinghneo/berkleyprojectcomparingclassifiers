# Comparing classifiers for bank telemarketing

Assignment 17.1 · Practical Application III

A Portuguese bank wants to decide whom to call first about a term deposit when its call team has limited time. This analysis compares logistic regression, k-nearest neighbors, decision trees, and support vector machines on the same bank-client features. It also tests whether prior contact history and an economic indicator improve the ranking. All models exclude call duration because it becomes available after the call.

[Open the executed notebook](comparing_classifiers.ipynb) for the 11 assignment questions, plots, model settings, and results.

## What the results show

- **Accuracy alone is a weak guide.** In the 8,236-contact holdout, 11.3% subscribed. Predicting “no” for every contact gave 88.7% accuracy and an average precision of 0.113. Average precision measures how well a model ranks the minority subscription class.
- **Prior campaign results were informative.** In the training data, 66.0% subscribed after a prior campaign success (1,094 contacts), compared with 14.0% after a prior failure and 8.8% with no reported prior outcome. These rates describe the bank's historical contacts.
- **The extended logistic model ranked subscribers best.** Holdout AP was **0.414**, compared with **0.215** for the decision tree, the strongest client-only model by CV. The AP gain was 0.199 (95% paired bootstrap interval 0.172 to 0.227).
- **The top fifth of the holdout concentrated subscribers.** The 1,647 highest-ranked contacts contained 575 subscribers (34.9% of calls), about 3.10 times the expected random-list rate, and reached 62.0% of all holdout subscribers.

| Tuned model | CV average precision | Holdout average precision | Holdout accuracy |
| --- | ---: | ---: | ---: |
| Logistic regression + pre-call features | 0.407 | 0.414 | 0.898 |
| Decision tree | 0.216 | 0.215 | 0.887 |
| KNN | 0.210 | 0.204 | 0.887 |
| Logistic regression | 0.204 | 0.201 | 0.887 |
| SVC | 0.175 | 0.172 | 0.888 |

The notebook also reports training accuracy, held-out accuracy, and fit times for default and tuned models. The confidence interval compares predictions for the same holdout rows. The data have no client ID or campaign ID, so repeated contacts and differences between campaigns may make a random holdout look more favorable than a later campaign.

## Next steps

Start with a later campaign that has customer IDs to verify the ranking. Then run a controlled pilot alongside the bank's current call-list process. Compare subscriptions per 100 calls, cost per additional subscription, and opt-outs before setting the call cutoff. The historical ranking estimates which contacted customers were likely to subscribe. A controlled pilot can establish whether calling them adds subscriptions.

## Run the notebook

1. Use Python 3.12 and install the packages with `python -m pip install -r requirements.txt`.
2. Download the [official Assignment 17.1 starter ZIP](https://mo-pcco.s3.us-east-1.amazonaws.com/BH-PCMLAI-R2-Master-EMCODE/module17/module17_starter.zip) and extract `data/bank-additional-full.csv` into the repository's `data/` directory. To use another location, set `BANK_CSV` to the CSV path before starting Jupyter.
3. Run `jupyter lab` from the repository root, open the notebook, and choose **Kernel → Restart Kernel and Run All Cells**. The full SVC grid can take several minutes.

The full input has 41,188 rows. The analysis removes 12 exact repeats, leaving 41,176. The course paper by Moro, Laureano, and Cortez describes 17 campaigns from May 2008 through November 2010.

Dataset: [UCI Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing). See also [Moro, Cortez, and Rita (2014), *A Data-Driven Approach to Predict the Success of Bank Telemarketing*](https://doi.org/10.1016/j.dss.2014.03.001).
