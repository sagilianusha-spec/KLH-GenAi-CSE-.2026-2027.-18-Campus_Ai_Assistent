# Week 2 – Multi-Provider LLM Client

## Overview
A Python application that can generate responses using either Google Gemini (cloud) or Ollama (local), through a shared client interface.

## Features
- Select the Gemini or Ollama provider at runtime.
- Uses an abstract `LLMProvider` interface.
- Gemini model fallback and retry handling for temporary availability errors.
- Sends prompts to the local Ollama API when Ollama is selected.
- Includes a unit test for the common client.

## Files
- `main.py` – provider selection, prompt input, and response display.
- `llm_client.py` – `LLMProvider`, `GeminiProvider`, `OllamaProvider`, and `LLMClient`.
- `test_client.py` – unit test using a fake provider.
- `.env` – Gemini API key.
- `requirements.txt` – Python dependencies.
- `.gitignore` – excludes private and generated files.

## Requirements
Python; Gemini API key for Gemini mode, or Ollama and the configured model for local mode.

## Setup and Run
1. Install: `pip install -r requirements.txt`
2. Configure `GEMINI_API_KEY` in `.env` if using Gemini.
3. For Ollama, install and run Ollama and ensure the `llama3.2` model is available.
4. Run: `python main.py`
5. Choose `gemini` or `ollama`, then enter a prompt.

## Tests
Run: `python -m unittest test_client.py`

## Learning Outcomes
Abstraction, provider-independent client design, API integration, local inference, retry/fallback behavior, and unit testing.
