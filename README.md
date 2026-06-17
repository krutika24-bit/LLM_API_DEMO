PaathSaathi LLM API Demo

A hands-on Jupyter Notebook demonstrating how to integrate a Large Language Model (LLM) with Python using Ollama, Requests, and Pydantic.

This project simulates a real-world educational use case where PaathSaathi helps students with scholarship-related queries through WhatsApp. The notebook shows how to send requests to an LLM, process responses, validate structured data, and handle errors securely.

Features
Send API requests to a local LLM using Ollama
Secure API key authentication using .env
Parse JSON responses from LLMs
Validate structured outputs with Pydantic
Handle common API and validation errors
Real-world scholarship support chatbot example
Tech Stack
Python 3.10+
Jupyter Notebook
Ollama
Requests
Pydantic
Python-dotenv
Project Structure
.
├── LLM_API_Demo.ipynb
├── .env
├── .env.example
└── README.md
Prerequisites
1. Install Ollama

Download and install Ollama:

https://ollama.com/download

Start the Ollama server:

ollama serve

Pull a model:

ollama pull llama3
2. Install Python Dependencies
pip install requests pydantic python-dotenv jupyter
Environment Setup

Create a .env file:

OLLAMA_BASE_URL=http://localhost:11434
PAATHSAATHI_API_KEY=my-secret-key
Running the Notebook

Launch Jupyter:

jupyter notebook

Open:

LLM_API_Demo.ipynb

Run all cells sequentially.

Learning Outcomes

This notebook covers:

Act 1: API Requests

Learn how to:

Build HTTP requests
Send prompts to Ollama
Receive model responses
Act 2: Authentication

Learn how to:

Store secrets securely
Validate API keys
Prevent unauthorized access
Act 3: JSON Parsing

Learn how to:

Extract model responses
Parse JSON returned by the LLM
Handle malformed outputs
Act 4: Pydantic Validation

Learn how to:

Define strict schemas
Validate LLM-generated data
Catch validation errors
Act 5: Structured Data Processing

Convert unstructured student messages into structured dashboard-ready information.

Act 6: Error Handling

Handle:

HTTP errors
Invalid JSON
Authentication failures
Validation exceptions
Example Use Case

Input:

Namaste, main STU-2847 hoon.
Mummy ki income Rs 2.8 lakh hai.
Merit scholarship ke liye apply karna hai,
par NSP pe income certificate reject ho gaya.

Output:

{
  "intent": "Scholarship Application Help",
  "urgency": "HIGH"
}
Educational Purpose

This project is designed for students learning:

LLM APIs
Prompt Engineering
Backend Development
Data Validation
AI Application Development
