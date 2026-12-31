# Women's Clothing Reviews | NLP Capstone

Part 1 explores customer reviews for a women's clothing e-commerce platform. The notebook covers data validation, rating distributions, lexical sentiment, frequent terms, and sentiment by product and customer groups.

## Findings

- The source workbook contains 23,486 rows. Removing three exact duplicates leaves 23,483.
- About 82.2% of reviews have a positive recommendation flag.
- TextBlob polarity generally increases with star rating, though mixed language can produce disagreement.

## Run locally

1. Use Python 3.11 or later and install dependencies with `python -m pip install -r requirements.txt`.
2. Obtain the authorized `Womens Clothing Reviews Data.xlsx` workbook. Place it next to the notebook or set the `REVIEW_DATA_PATH` environment variable to its path.
3. Open `part1_exploration.ipynb` in Jupyter and run all cells.

The source workbook and course brief are excluded because the supplied brief restricts redistribution. Review text is not included in the notebook outputs.

## Project roadmap

- [x] Part 1 · Data preparation, exploratory analysis and sentiment
- [x] Part 2 · Recommendation and rating prediction
- [x] Part 3 · Topic discovery and interpretation

## Notes

Part 2 uses class-weighted logistic regression with a random review holdout. Scores may not generalize to unseen products. Part 3 uses a reproducible sample for topic modeling and clustering. Sentiment labels use heuristic TextBlob polarity thresholds. Group averages are descriptive and can reflect differences in product mix and review selection.

The source workbook and course brief are excluded because the supplied brief restricts redistribution. Review text is not included in notebook outputs.
