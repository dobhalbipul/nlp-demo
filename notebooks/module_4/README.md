# Module 4 - Text Classification

This module contains notebooks for text classification using the IMDB movie review dataset.

## Dataset Information

The `IMDB-Dataset.csv` file is required for the notebooks in this module but is not included in the repository due to its large size (63.14 MB).

### How to get the dataset:

1. **Download from Kaggle**: 
   - Visit: https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews
   - Download the dataset and place it in this directory as `IMDB-Dataset.csv`

2. **Using Kaggle API** (if you have it configured):
   ```bash
   kaggle datasets download -d lakshmi25npathi/imdb-dataset-of-50k-movie-reviews
   unzip imdb-dataset-of-50k-movie-reviews.zip
   ```

3. **Alternative sources**:
   - The dataset is also available from various ML repositories
   - Make sure the file has columns: `review` and `sentiment`

## Notebooks in this module:

- `m4_code.ipynb` - Basic text classification techniques
- `text_classification.ipynb` - Advanced text classification with IMDB dataset

## Note:
Make sure to place the `IMDB-Dataset.csv` file in this directory before running the notebooks.
