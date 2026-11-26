# nlp-lec4-text-classification
text classification code for my YT course on NLP

Dataset - https://www.kaggle.com/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews

## Local setup (Windows)

Prerequisites: [uv](https://docs.astral.sh/uv/) (`winget install astral-sh.uv`), VS Code with the **Python** and **Jupyter** extensions.

```powershell
# 1. Python 3.12 + virtual environment + packages
uv python install 3.12
uv venv --seed --python 3.12 .venv
uv pip install --python .venv -r requirements.txt

# 2. Language data / models
.\.venv\Scripts\python.exe -m spacy download en_core_web_sm
.\.venv\Scripts\python.exe -c "import nltk; [nltk.download(p) for p in ('stopwords','punkt','punkt_tab')]"

# 3. Dataset -> "IMDB Dataset.csv" in the repo root (git-ignored)
curl.exe -L -o imdb.zip https://www.kaggle.com/api/v1/datasets/download/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews
Expand-Archive imdb.zip -DestinationPath . ; Remove-Item imdb.zip
```

Then open a notebook in VS Code and pick the **.venv (Python 3.12)** kernel (top-right "Select Kernel").

### Notes
- `word2vec.ipynb` (Average Word2Vec) runs fully with the setup above.
- `text-classification.ipynb` has an optional cell that loads Google's pre-trained
  `GoogleNews-vectors-negative300.bin` (~1.6 GB, not included). Skip that cell, or download the file separately.
- The two `!pip install ... en_core_web_sm` / `!python -m spacy download` cells are already handled by step 2; skip them.
