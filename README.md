# LLM Gateway

Unified multi-provider LLM gateway exploring request routing, model fallbacks, and response caching across different AI providers through a single interface.

## Tech Stack
- **Gateway & Routing:** LiteLLM, FastAPI (in-memory caching)
- **Frameworks & Providers:** LangChain, OpenAI, Google Gemini, Groq
- **Environment:** Python, Jupyter Notebook, `uv`

## Setup
1. Install dependencies: `pip install -r requirements.txt` (or `uv sync`)
2. Add API keys (`OPENAI_API_KEY`, `GOOGLE_API_KEY`, `GROQ_API_KEY`) in `.env`
3. Open `LLM_Gateways/1-LLM_Gateways.ipynb` to run examples.
