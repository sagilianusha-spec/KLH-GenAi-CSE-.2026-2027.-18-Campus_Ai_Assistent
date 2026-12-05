# Positional Encoding

## Objective
Generate sinusoidal positional encodings and add them to token embeddings so a Transformer can represent the order of tokens in a sequence.

## Requirements
- Python 3
- NumPy

## Installation
If NumPy is not already installed, run:

```bash
pip install numpy
```

## How to Run
1. Open `01_Positional_Encoding_Completed.ipynb` in Jupyter Notebook or Google Colab.
2. Run the cells from top to bottom, or select **Runtime → Run all** in Google Colab.
3. Review the positional encoding matrix and the final embedding matrix.

## Implementation
- Defines the sentence: `The dog chases the cat`.
- Creates illustrative word embeddings with an embedding dimension of 5.
- Calculates positional values using sine for even dimensions and cosine for odd dimensions.
- Adds the positional encoding matrix to the embedding matrix.
- Checks that the matrices have matching dimensions.

## Expected Result
The notebook displays the original embeddings, the positional encoding matrix, and the final combined encoding. The final matrix has shape `(5, 5)`.

## Conclusion
Positional encoding provides information about token positions. It allows a Transformer to use sequence-order information along with token embeddings.

## Note
The word embeddings in this exercise are sample values for demonstration; they are not embeddings trained by a language model.
