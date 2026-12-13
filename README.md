# NLP Text Analyzer

A Python-based Natural Language Processing (NLP) project using NLTK to analyze and process English text. This project demonstrates fundamental NLP techniques, including sentence and word tokenization, stopword removal, part-of-speech tagging, stemming, lemmatization, word frequency analysis, and text statistics.

## Overview

Natural Language Processing enables computers to process and analyze human language.

This project provides a practical introduction to NLP by applying several text-processing techniques to an input sentence or paragraph. It transforms raw text into structured linguistic information and provides useful statistics about the text.

The project is implemented in a Jupyter Notebook, with each processing step explained and demonstrated using Python.


## Features

- **Sentence Tokenization:** Split a paragraph into individual sentences.
- **Word Tokenization:** Divide sentences into individual words and punctuation tokens.
- **Stopword Removal:** Remove common English words that may be less useful for text analysis.
- **Part-of-Speech Tagging:** Identify grammatical categories such as nouns, verbs, adjectives, and adverbs.
- **Stemming:** Reduce words to their root-like forms using the Porter Stemmer.
- **Lemmatization:** Convert words into their dictionary forms using WordNet.
- **Word Frequency Analysis:** Identify and count the most frequently occurring words.
- **Text Statistics:** Calculate the number of sentences, tokens, filtered words, and unique words.
- **Vocabulary Richness:** Calculate the ratio of unique words to filtered words.


## Technologies Used

- **Python** – Main programming language.
- **NLTK** – Natural Language Processing toolkit.
- **WordNet** – Lexical database used for lemmatization.
- **Jupyter Notebook** – Interactive environment for developing and demonstrating the project.


## How It Works

The text analysis pipeline follows these steps:

1. Load the input text.
2. Split the text into sentences.
3. Tokenize the text into words.
4. Remove punctuation and English stopwords for selected analysis steps.
5. Apply part-of-speech tagging.
6. Perform stemming and lemmatization.
7. Calculate word frequencies.
8. Generate text statistics and vocabulary richness.


## Installation

Clone the repository:

```bash
git clone https://github.com/Matin-python/NLP-Text-Analyzer.git
```

Navigate to the project directory:

```bash
cd NLP-Text-Analyzer
```


Install the required libraries:

```bash
pip install -r requirements.txt
```


## Required NLTK Resources

The project uses several NLTK datasets. Download them before running the notebook:

```python
import nltk

nltk.download('punkt_tab')
nltk.download('averaged_perceptron_tagger_eng')
nltk.download('stopwords')
nltk.download('wordnet')
nltk.download('omw-1.4')
```

These resources provide the tokenizer data, English POS-tagging model, stopword list, and lexical data required by the project.


## How to Run

Open the Jupyter Notebook:

```bash
jupyter notebook NLP-Text-Analyzer.ipynb
```

Run the notebook cells in order.

You can modify the input text to analyze your own sentences or paragraphs.


## Example

Input text:

```text
Hi, my name is Mohammad Reza. I'm learning Python to improve myself.
Natural Language Processing is an interesting field of artificial intelligence.
```

Example tokenization output:

```python
[
    'Hi', ',', 'my', 'name', 'is', 'Mohammad', 'Reza', '.',
    'I', "'m", 'learning', 'Python', 'to', 'improve', 'myself', '.'
]
```

The project then performs additional analysis, including stopword removal, POS tagging, stemming, lemmatization, and word frequency calculation.


## Project Structure

```text
NLP-Text-Analyzer/
│
├── NLP-Text-Analyzer.ipynb
├── README.md
└── requirements.txt
```


## Requirements

The project requires the following Python libraries:

```text
nltk
```


## Limitations

- The current implementation focuses on English text.
- POS tagging and lemmatization depend on the accuracy of NLTK's pretrained resources.
- Stemming may produce words that are not valid dictionary entries.
- Stopword removal may remove words that are important in some contexts.
- Vocabulary richness can be affected by text length and preprocessing choices.
- The project currently analyzes text provided directly in the notebook.


## Future Improvements

Potential improvements include:

- Named Entity Recognition (NER).
- Sentiment analysis.
- Word frequency visualization.
- Support for loading text from files.
- Text summarization.
- Support for additional languages.
- A simple graphical user interface.


## Contributing

Contributions are welcome.

You can improve the feature engineering, add new classification algorithms, improve the evaluation process, or add additional visualizations to the project.


## License

This project is licensed under the **MIT License**.

See the `LICENSE` file for more information.


## Author

**Mohammad Reza Bakhshandeh**

Electrical Engineering (Electronics) Graduate

Interested in Python Development, Machine Learning, Computer Vision, Artificial Intelligence, and Data Science.
