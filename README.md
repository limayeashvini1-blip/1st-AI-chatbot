# 🤖 AI Chat Assistant

A simple chatbot web app built with [Streamlit](https://streamlit.io/) that supports both **OpenAI** and **Google Gemini** as language model providers, switchable via a config file.

## Features

- Chat interface with conversation history
- Switch between OpenAI (`gpt-4o-mini`) and Gemini (`gemini-2.0-flash`) via `config.json`
- Configurable temperature, top_p, and max tokens per provider
- Reset conversation button

## Tech Stack

- Python
- Streamlit
- OpenAI API
- Google Generative AI (Gemini) API

## Setup

1. Clone the repo:
   ```
   git clone https://github.com/limayeashvini1-blip/1st-AI-chatbot.git
   cd 1st-AI-chatbot
   ```

2. Create a virtual environment and install dependencies:
   ```
   python -m venv myenv
   myenv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Create a `.env` file in the project root with your API keys:
   ```
   OPENAI_API_KEY=your_openai_key_here
   GEMINI_API_KEY=your_gemini_key_here
   ```

4. Choose your provider in `config.json` (`"provider": "openai"` or `"provider": "gemini"`).

5. Run the app:
   ```
   streamlit run app.py
   ```

## Project Structure

- `app.py` — Streamlit UI and chat loop
- `llm_providers.py` — provider-specific logic for OpenAI and Gemini
- `config.json` — model and generation settings per provider
