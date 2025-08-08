# NLP Demo Project

A comprehensive Natural Language Processing demonstration project featuring various NLP techniques and libraries including NLTK, spaCy, and scikit-learn.

## Features

- Text preprocessing and tokenization
- Named Entity Recognition (NER)
- Text classification and sentiment analysis
- Resume classification system
- Document processing with pandas and python-docx
- Data visualization with plotly and matplotlib

## Installation

### Using pip

```bash
pip install -r requirements.txt
```

### Using uv (recommended)

```bash
uv sync
```

### Using conda

```bash
conda env create -f environment.yml
conda activate nlp-demo
```

## Project Structure

```
nlp-demo/
├── main.py                 # Main application entry point
├── notebooks/              # Jupyter notebooks for demos
│   ├── module_1/           # Basic NLP operations
│   ├── module_2/           # Text preprocessing
│   ├── module_3/           # Advanced tokenization
│   ├── module_4/           # Text classification
│   └── module_5/           # Resume classification
├── requirements.txt        # Python dependencies
├── pyproject.toml         # Project configuration
└── README.md              # This file
```

## Usage

1. Clone the repository
2. Install dependencies using one of the methods above
3. Run the main script: `python main.py`
4. Explore the Jupyter notebooks in the `notebooks/` directory

## Requirements

- Python 3.10+
- See `requirements.txt` for complete list of dependencies

## Development

For development, install additional dependencies:

```bash
pip install -r requirements-dev.txt
```

## License

This project is for educational purposes.
