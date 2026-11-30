# Week 1 – Basic LLM API Integration

## Overview
This project demonstrates how to connect a Python program to Google's Gemini API and generate a response to a prompt.

## Features
- Reads the Gemini API key from a `.env` file using `python-dotenv`.
- Sends a predefined prompt to the Gemini API using `urllib.request`.
- Parses the JSON response and prints the generated text.
- Handles errors during the API request.

## Files
- `main.py` – sends the prompt and displays the LLM response.
- `.env` – stores `GEMINI_API_KEY` (keep this file private).
- `.gitignore` – excludes environment and sensitive files.

## Requirements
- Python
- A valid Gemini API key
- Internet access
- `python-dotenv`

## Setup and Run
1. Install the dependency: `pip install python-dotenv`
2. Put your API key in `.env` as `GEMINI_API_KEY=your_key_here`.
3. Run: `python main.py`

The program asks the Gemini model: “What is Artificial Intelligence? Explain in simple words.” and prints the response.

## Learning Outcomes
API requests, JSON payloads and responses, environment variables, basic LLM integration, and exception handling.
