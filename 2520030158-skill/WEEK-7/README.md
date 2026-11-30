# Week 7 – Autoregressive Text Generation

## Overview
This project demonstrates a simple autoregressive text-generation process using a word-transition model built from a small training text.

## How It Works
1. A short training text is converted to lowercase and split into words.
2. Each word is associated with the words that appear immediately after it in the training text.
3. Starting from a selected word, the program randomly chooses one of the recorded next words.
4. The chosen word becomes the current word for the next iteration.
5. Generation stops after the configured number of steps or when the current word has no recorded transition.

## Files
- `autoregression.py` – builds the word-transition model and generates text.
- `README.md` – project documentation.

## Requirements
Python 3. The program uses the standard library only.

## Run
Execute: `python autoregression.py`

The script starts from the word `the` and generates up to ten additional words using the learned transitions.

## Learning Outcomes
Autoregressive generation, next-word transitions, simple probabilistic text generation, and the idea of feeding generated output back as the next input.
