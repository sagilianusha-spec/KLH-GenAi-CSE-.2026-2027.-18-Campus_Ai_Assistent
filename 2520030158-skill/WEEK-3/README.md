# Week 3 – LLM Usage Monitoring and Logging

## Overview
This project builds on multi-provider LLM usage by recording response and usage metrics, estimating hosted API costs, and logging records to MongoDB.

## Features
- Supports Gemini and Ollama through provider classes and a shared client.
- Represents generated text and token counts using `LLMResult`.
- Measures request latency and tracks input/output tokens.
- Estimates Gemini API costs using configured per-million-token prices.
- Logs usage records to MongoDB, including provider, model, token counts, latency, cost, status, attempts, and timestamp.
- Includes retry/fallback handling and a unit test with fake provider/logger objects.

## Files
- `main.py` – selects provider, collects prompt, and displays output.
- `llm_client.py` – provider logic, result data class, and monitoring calculations.
- `usage_logger.py` – MongoDB connection and usage-record logging.
- `test_client.py` – tests client behavior and logging.
- `.env` – configuration such as API key, MongoDB URI, and pricing.
- `requirements.txt` – dependencies.

## Requirements
Python, Gemini API key when using Gemini, MongoDB connection, or Ollama with the `llama3.2` model for local inference.

## Setup and Run
1. Install: `pip install -r requirements.txt`
2. Configure required values in `.env` (including `GEMINI_API_KEY`, `MONGODB_URI`, and pricing variables).
3. Ensure MongoDB is accessible. For Ollama mode, ensure Ollama and `llama3.2` are running.
4. Run: `python main.py`
5. Select provider and enter a prompt.

## Tests
Run: `python -m unittest test_client.py`

## Learning Outcomes
LLM observability, MongoDB integration, token usage tracking, latency measurement, cost estimation, error handling, and testing.

> Security: Do not commit or share `.env` credentials. If credentials were exposed, rotate them.
