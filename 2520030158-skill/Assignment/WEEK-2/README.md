# Self-Attention Calculation

## Objective
Calculate attention scores and attention weights for the query word **Love** against the key vectors for **I**, **Love**, and **AI**.

## Requirements
- Python 3
- NumPy

## Installation
If NumPy is not already installed, run:

```bash
pip install numpy
```

## How to Run
1. Open `02_Self_Attention_Calculation_Completed.ipynb` in Jupyter Notebook or Google Colab.
2. Run all cells in order.
3. Review the similarity scores, attention weights, and context vector.

## Implementation
- Defines the query vector for `Love`.
- Defines key vectors for `I`, `Love`, and `AI`.
- Calculates dot-product similarity scores between the query and each key.
- Applies softmax to convert the scores into weights that sum to 1.
- Uses the attention weights and value vectors to calculate a context vector.

## Expected Result
The dot-product scores are:
- I: 1
- Love: 2
- AI: 1

The attention weights are approximately:
- I: 0.2119
- Love: 0.5761
- AI: 0.2119

The context vector is approximately `[0.7881, 0.7881]`.

## Conclusion
The query word **Love** gives the highest attention weight to the key for **Love**, because it has the highest dot-product score. The attention weights sum to 1.

## Note
This is a small illustrative example. The same vectors are used as keys and values for simplicity. Full Transformer attention uses learned query, key, and value projections and commonly scales the dot products.
