# Token Economy

## Objective
Compare token usage between a verbose prompt and a shorter optimized prompt, and calculate the token savings and percentage reduction.

## Requirements
- Python 3
- `tiktoken` (recommended for accurate token counts)

## Installation
Install the tokenizer package in a notebook cell:

```python
%pip install tiktoken
```

Then rerun the notebook from the beginning.

## How to Run
1. Open `03_Token_Economy_Completed.ipynb` in Jupyter Notebook or Google Colab.
2. If `tiktoken` is unavailable, run the installation command above.
3. Run all cells.
4. Compare the original and optimized prompt token counts.

## Implementation
- Defines an original, detailed prompt about machine learning.
- Defines a shorter optimized version that preserves the main request.
- Uses the `cl100k_base` encoding from `tiktoken` when installed.
- Calculates the number of tokens saved and the percentage reduction.
- Uses a word-and-punctuation fallback count if `tiktoken` is not installed.

## Expected Result
The notebook prints both prompts, their token counts, the number of tokens saved, and the percentage reduction.

**Important:** The exact values depend on the tokenizer. The fallback count is only an approximation and is not equivalent to a model tokenizer.

## Conclusion
Prompt optimization can reduce input-token usage while retaining the essential instruction. Shortening should not remove important requirements or context.
