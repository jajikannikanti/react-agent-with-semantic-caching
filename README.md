# Project 2 — Multi-Tool Research Agent with Memory

A research agent built from scratch that orchestrates multiple tools, manages
memory across turns, and skips the LLM entirely when a semantically similar
question was already answered.

## What it does

- Searches the web, reads files, runs calculations, and recalls past sessions
- Caches answers by meaning, not exact text — ask the same question differently
  and it still hits the cache
- Compresses long conversations into summaries so context never overflows
- Gives the agent explicit control over its own memory via a memory_search tool

## Tech stack

- **Groq + LLaMA 3.3 70B** — fast, free inference
- **Tavily** — clean web search API, no scraping
- **sentence-transformers (all-MiniLM-L6-v2)** — local embeddings, no API cost
- **ChromaDB** — persistent vector store for semantic cache and long-term memory

## Architecture

- main.py → agent.py → tools.py → memory.py
- `memory.py` — embeddings, ChromaDB, semantic cache, memory search
- `tools.py` — tool registry and all tool functions
- `agent.py` — agent loop, tool execution, sliding window memory
- `main.py` — user interface, conversation state

## How to run

```bash
pip install groq tavily-python chromadb sentence-transformers python-dotenv
```

Create a `.env` file:

GROQ_API_KEY=your_key
TAVILY_API_KEY=your_key

```bash
python main.py
```

## How it works

**Tool registry** — tools are defined as a dictionary. The prompt builds itself
from this dict automatically. Adding a tool means one dict entry, nothing else
changes.

**Memory layers** — two layers. Short-term is a history list that gets
compressed into a summary when it gets too long. Long-term is ChromaDB —
answers persist across sessions and the agent can query them explicitly via
memory_search.

**Semantic cache** — before every LLM call, the query is embedded and checked
against ChromaDB. If a past answer has cosine similarity above 0.92, it returns
immediately without touching the LLM.

## Example output

=== Research Agent ===
Commands: 'exit' to quit, 'reset' to clear history

You: sqrt(144) + 50
[CACHE_HIT] similarity = 1.000

Agent: 62.0

You: what do you remember about RAG
[CACHE_HIT] similarity = 1.000

Agent: https://arxiv.org/abs/2501.09136

You: what is fine-tuning
[STEP 1] memory_search → [0.21] Q : quit
A : 

[0.16] Q : srqt(144)+50
A : 

[0.08] Q : sqrt(144)+50
A : 62.0

[0.07] Q : what do you remember about RAG
A : https://arxiv.org/abs/2501.09136

[0.06] Q : search for recent RAG r
[STEP 2] web_search → Title: Fine-tuning (deep learning) - Wikipedia
URL: https://en.wikipedia.org/wiki/Fine-tuning_(deep_learning)
Snippet: In deep learning, **fine-tuning** is the process of adapting a computational mode

Agent: Fine-tuning is the process of adapting a pre-trained model to perform a different, usually more specific, task by further training it on task or domain-specific data, allowing for faster and more efficient development of specialized artificial intelligence (AI) models.

You: exit

## What I learned

I learned how to use semantic caching to lookup previously answered question that is similar to the current query, and to retrieve it using cache_lookup to the answer tbe current query. 