# Contributing to NLP Demo Project

Thank you for your interest in contributing to this project! This document provides guidelines and information about contributing.

## Getting Started

1. Fork the repository
2. Clone your fork locally
3. Create a new branch for your feature/bugfix
4. Make your changes
5. Test your changes
6. Submit a pull request

## Development Setup

1. Install dependencies:
   ```bash
   uv sync
   ```

2. Download required models and data:
   ```bash
   # spaCy model
   uv run python -m spacy download en_core_web_sm
   
   # NLTK data
   uv run python -c "
   import nltk
   nltk.download('punkt')
   nltk.download('stopwords')
   nltk.download('wordnet')
   nltk.download('averaged_perceptron_tagger')
   nltk.download('maxent_ne_chunker')
   nltk.download('words')
   nltk.download('gutenberg')
   "
   ```

## Code Style

- Follow PEP 8 style guidelines
- Use meaningful variable and function names
- Add comments for complex logic
- Keep notebook cells well-documented

## Testing

- Test all notebook cells before submitting
- Ensure the main script runs without errors
- Verify that new dependencies are properly added to requirements

## Submitting Changes

1. Ensure your code follows the style guidelines
2. Update documentation if needed
3. Add your changes to the appropriate section
4. Submit a pull request with a clear description

## Notebook Guidelines

- Keep outputs cleared before committing (except for demonstration purposes)
- Add markdown cells to explain the purpose of each section
- Ensure all imports are at the top of the notebook
- Test that notebooks run from start to finish

## Questions?

Feel free to open an issue if you have questions about contributing.
