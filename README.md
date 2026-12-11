# Context Window Based Chatbot Using Groq API

## Project Overview

This project implements an AI-powered chatbot using the Groq API with context window-based conversation history. The chatbot maintains previous user messages and AI responses to provide context-aware and continuous conversations.

It demonstrates how Large Language Models (LLMs) use conversation history to understand follow-up questions and generate relevant responses.

## Objectives

- Integrate the Groq API with Python.
- Implement conversation history management.
- Maintain context across multiple user interactions.
- Limit conversation history using a configurable message window.
- Generate context-aware responses using an LLM.

## Technologies Used

- **Programming Language:** Python
- **LLM API:** Groq API
- **Model:** openai/gpt-oss-20b
- **Development Environment:** Google Colab
- **Library:** Groq Python SDK

## Key Features

### 1. Groq API Integration
Connects to the Groq API to generate AI-powered responses.

### 2. Conversation History
Stores previous user messages and assistant responses in a Python list.

### 3. Context Window Management
Maintains a configurable conversation history limit using `MAX_HISTORY_MESSAGES`.

### 4. Context-Aware Responses
Sends previous conversation messages along with the latest user input so the model can understand the conversation context.

### 5. Secure API Key Management
Uses Google Colab Secrets to securely access the Groq API key without hardcoding credentials.

## Project Workflow

1. Install the required Python library.
2. Import the necessary modules.
3. Configure the Groq API connection.
4. Select an available Groq model.
5. Initialize conversation history.
6. Define the context-aware chatbot function.
7. Send user messages along with conversation history.
8. Store the generated responses for future interactions.

## How to Run

1. Open the Google Colab notebook.
2. Configure your `GROQ_API_KEY` using Google Colab Secrets.
3. Run the notebook cells in sequential order.
4. Initialize the chatbot.
5. Enter questions and test follow-up conversations.

## Example

**User:** My name is Anitha.

**Assistant:** Nice to meet you, Anitha!

**User:** What is my name?

**Assistant:** Your name is Anitha.
The chatbot uses the previous conversation history to answer the follow-up question.

## Learning Outcomes
- Understanding context windows in Large Language Models.
- Working with the Groq API.
- Managing conversation history in Python.
- Understanding system, user, and assistant message roles.
- Implementing context-aware AI applications.

## Security Note
API keys and other sensitive credentials should never be committed to a public repository. Use environment variables or secure secret-management services.
Developed as part of a Day 4 AI/LLM learning assignment.

## License
This project is intended for educational and learning purposes.
