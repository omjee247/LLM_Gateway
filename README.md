# LLM Gateway

Built an LLM gateway using LiteLLM and LangChain to call OpenAI, Gemini, and Groq through a single interface instead of managing separate SDKs for each provider.

It covers automatic model fallbacks when a provider fails, per-call token cost tracking, in-memory query caching, and multi-key load balancing (`least-busy` and latency-based routing). Also includes a small LangChain router demo that picks different models depending on the user's query type.

