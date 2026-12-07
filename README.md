# Keyword Network Analysis

This project builds a network from the keywords attached to academic research articles. Two keywords are linked when they appear in the same article, and the link is stronger the more articles they share. The network is then used to find the most central keywords and the most frequent keyword pairs.

## Repository contents

| Path | Description |
|---|---|
| `notebook.ipynb` | Jupyter Notebook with all code, outputs, and explanations for the seven tasks |
| `report.md` | Short written report that explains what the results mean in plain English |
| `data/keywords_data.csv` | Source dataset: one row per article, with a title and up to 12 keywords |

## What the notebook does

1. Loads the dataset.
2. Builds a symmetric keyword co-occurrence (adjacency) matrix.
3. Converts the matrix into a weighted network with NetworkX.
4. Computes node degree and node strength.
5. Lists the top 10 keywords by degree and by strength.
6. Lists the top 10 keyword pairs by weight.
7. Plots strength against degree.

## How to run

Install the dependencies:

```
pip install pandas networkx matplotlib nltk jupyter
```

Then open `notebook.ipynb` from the repository root and run all cells. The data is loaded with the relative path `data/keywords_data.csv`, so the notebook must be run from the root folder.




**AI use disclosure:** I used Claude Sonnet 5.5 (Anthropic) for this project. I used it during development of the project,and troubleshoot Git and GitHub setup. I reviewed the results and the report before submitting.