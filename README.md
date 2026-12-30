# Typo Robustness of Sentiment Classifiers

A small exploratory study of how a single spelling error affects
TF-IDF + Logistic Regression and fine-tuned DistilBERT.

## Results (accuracy)

| Test data | TF-IDF + LR | DistilBERT |
|---|---|---|
| IMDb test set (400 reviews) | 84.50% | 88.75% |
| Original sentences (100) | 73% | 97% |
| Misspelled sentences (100) | 54% | 78% |

Both models lost 19 percentage points on misspelled sentences.

## Repository structure
- `notebooks/`: training, evaluation and typo robustness test
- `data/`: 100 original and misspelled sentence pairs
- `results/`: result figure
- `report/`: project report

## How to run
1. Open the notebooks in Google Colab (GPU recommended for training).
2. Run `01_train_and_evaluate.ipynb` to train and save the models.
3. Upload the CSV from `data/` to your Drive project folder.
4. Run `02_typo_robustness_test.ipynb`.

### Note on file paths
The Google Drive paths in the notebooks are from my own Drive and will
not work for you. Before running, mount your Drive and update these to
your project folder:

- Notebook 1: `output_dir` and `SAVE_DIR`
- Notebook 2: `MODEL_DIR` and `PROJECT_DIR`

## Data
The sentence pairs were generated using ChatGPT and manually reviewed
by the author. IMDb reviews are loaded from `stanfordnlp/imdb`.

## Limitations
Small training set, one random seed, short generated sentences, and
one spelling error per sentence.
