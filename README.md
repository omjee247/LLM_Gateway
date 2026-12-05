# LLM Gateway

Notebook implementation (`LLM_Gateways/1-LLM_Gateways.ipynb`) building a unified LLM gateway with **LiteLLM** and **LangChain**.

## Covered in Repo
- Unified `completion()` calls across OpenAI, Google Gemini, and Groq
- Automatic provider fallbacks and per-call cost tracking (`completion_cost`)
- In-memory response caching (`litellm.caching.Cache`)
- `LiteLLM Router` with multi-key load balancing (`least-busy` and latency-based routing)
- `ChatLiteLLM` + LangChain (`ChatPromptTemplate`, `StrOutputParser`) task-aware router demo

## Setup
```bash
uv sync   # or: pip install -r requirements.txt
```
