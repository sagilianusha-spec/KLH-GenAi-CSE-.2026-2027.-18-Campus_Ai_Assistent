# Week 4 – Multilingual Tokenizer Comparison

## Overview
This project compares three subword-tokenization approaches using pretrained tokenizers from Hugging Face Transformers. It processes example sentences in English, Telugu, and Hindi.

## Tokenizers
- **BPE** – GPT-2 (`gpt2`)
- **WordPiece** – Multilingual BERT (`bert-base-multilingual-cased`)
- **SentencePiece** – XLM-R (`xlm-roberta-base`)

## Features
For each sample sentence, the script prints the input text, token strings, token IDs, and token count for each tokenizer.

## Files
- `tokenizer_comparision.py` – loads tokenizers and performs the comparison.
- `requirements.txt` – lists `transformers` and `sentencepiece`.

## Setup and Run
1. Install: `pip install -r requirements.txt`
2. Run: `python tokenizer_comparision.py`

The tokenizer models may be downloaded on first use, so internet access may be required.

## Learning Outcomes
Subword tokenization, token IDs, tokenizer differences, and multilingual text processing.
