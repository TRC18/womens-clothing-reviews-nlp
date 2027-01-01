# Women's Clothing Reviews | NLP 

NLP analysis of customer reviews for a women's clothing e-commerce platform in three notebooks: exploration and sentiment, recommendation and rating prediction, and topic discovery.

## Findings

- The source workbook contains 23,486 rows. Removing three exact duplicates leaves 23,483.
- About 82.2% of reviews have a positive recommendation flag.
- TextBlob polarity rises with star rating, but only 6% of 1-star reviews are labelled negative.
- Recommendation from review text: ROC AUC 0.941 on a random holdout and 0.947 on unseen products.
- Recommendation from customer and product metadata: ROC AUC 0.538, close to random.
- Rating from text: 61% accuracy against a 56% majority baseline; mean absolute error 0.49 stars against 0.80.
- Review themes centre on fit, size, fabric and colour. K-means clusters overlap heavily (silhouette 0.009).

## Run locally

1. Use Python 3.11 or later and install dependencies with `python -m pip install -r requirements.txt`.
2. Obtain the `Womens Clothing Reviews Data.xlsx` workbook. Place it next to the notebook or set the `REVIEW_DATA_PATH` environment variable to its path.
3. Open the notebooks in Jupyter (parts 1 to 3) and run all cells.


## Project roadmap

- [x] Part 1 · Data preparation, exploratory analysis and sentiment
- [x] Part 2 · Recommendation and rating prediction
- [x] Part 3 · Topic discovery and interpretation

## Notes

Part 2 uses class-weighted logistic regression with a random review holdout. A single product-level holdout checks unseen products. Part 3 uses a reproducible sample for topic modeling and clustering. Sentiment labels use heuristic TextBlob polarity thresholds. Group averages are descriptive and can reflect differences in product mix and review selection.

The source workbook and course brief are excluded because the supplied brief restricts redistribution. Review text is not included in notebook outputs.
