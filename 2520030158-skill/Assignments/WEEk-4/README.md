# Tokenization: BPE and WordPiece

## Objective
Demonstrate two subword tokenization methods: Byte Pair Encoding (BPE) and WordPiece.

## Requirements
- Python 3
- Python standard library only (`collections`)

## Installation
No additional package installation is required.

## How to Run
1. Open `04_Tokenization_BPE_and_WordPiece_Completed.ipynb` in Jupyter Notebook or Google Colab.
2. Run all cells in order.
3. Review the BPE merge iterations and WordPiece tokenization results.

## Part A: Byte Pair Encoding (BPE)
- Starts with individual characters and an end-of-word marker.
- Uses the sample word frequencies:
  - Low: 5
  - Lower: 2
  - Newest: 3
  - Wildest: 4
- Counts adjacent symbol pairs, taking word frequency into account.
- Merges the most frequent pair over 10 iterations.
- Displays the pair frequencies and updated tokens at each iteration.

## Part B: WordPiece
- Uses a small illustrative vocabulary of whole-word and continuation subword units.
- Applies greedy longest-match-first tokenization.
- Uses the `##` prefix to mark continuation pieces.
- Returns `[UNK]` when the word cannot be segmented using the provided vocabulary.

## Expected Result
The notebook displays BPE merge steps and final BPE tokens. The WordPiece demonstration produces tokenizations for `Low`, `Lower`, `Newest`, `Wildest`, and `Unknown`. The last example is represented as `[UNK]`.

## Conclusion
BPE learns merges by repeatedly joining frequent adjacent symbols. WordPiece tokenizes using a vocabulary and a greedy longest-match procedure. Both methods represent words using reusable subword units.

## Note
The WordPiece vocabulary is intentionally small and illustrative; it is not a pretrained model vocabulary. The BPE exercise uses a limited sample corpus and a fixed number of merge iterations.
