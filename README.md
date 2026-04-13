# News Article Classifier

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Category](https://img.shields.io/badge/Category-NLP-green)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-orange)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

## Overview
Multi-class topic classification with TF-IDF, Naive Bayes, and fine-tuned DistilBERT.

## Tech Stack
sklearn,nltk,transformers,pandas

## Project Structure
```
news-article-classifier/
├── data/               # Raw & processed datasets
├── notebooks/          # Jupyter exploration notebooks
│   └── exploration.ipynb
├── src/                # Source code
│   ├── __init__.py
│   ├── data_loader.py
│   ├── model.py
│   └── evaluate.py
├── tests/              # Unit tests
├── requirements.txt
├── main.py
└── README.md
```

## Quick Start
```bash
git clone https://github.com/singiredds-boop/news-article-classifier.git
cd news-article-classifier
pip install -r requirements.txt
python main.py
```

## Results
> Run `python main.py` to see model metrics and outputs.

## Contributing
Pull requests are welcome! Please open an issue first to discuss what you'd like to change.

## License
MIT
