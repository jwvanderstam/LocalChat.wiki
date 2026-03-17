# LocalChat

LocalChat is a local‑first chat application focused on one thing: giving you a **sovereign** chatbot that you fully control, running on your own hardware, using free and open models to reason over your own documents.

***

## Why this project exists

This project started as a way to brush 20 years of rust off my coding experience.  
It is mostly meant as a learning journey into modern techniques, tools, and best practices, while building something that is actually useful in day‑to‑day work.

Along the way, the goal evolved from “just experiment with code” to “build a serious, maintainable local RAG stack” with production‑style patterns: typed Python, tests, CI, modular architecture, and a clear security story.

***

## Core idea: a sovereign RAG chatbot

The key purpose of LocalChat is to create a sovereign chatbot that can:

- Run locally, without depending on proprietary cloud AI services.  
- Use freely available LLMs (via tools like Ollama) to answer questions.  
- Perform Retrieval‑Augmented Generation (RAG) over your own documents.  
- Keep your data under your control, in your own database and file system.

Instead of sending your data to someone else’s server, LocalChat ingests and indexes your documents locally, then uses a local model to answer questions grounded in that private knowledge.

***

## What LocalChat aims to provide

- A modern, modular reference implementation of a local RAG stack.  
- A playground to explore hybrid search (vector + BM25), chunking strategies, caching, and prompt design.  
- A practical tool you can actually use to query PDFs, knowledge bases, and other files on your machine.  
- A platform to learn from and extend: swap models, tweak retrieval, add tools, and adapt it to your own workflows.

If you are interested in modern Python, RAG architectures, or building fully local AI assistants, this repository is both a learning resource and a solid starting point for your own sovereign chatbot.


Feel free to contribute via the feedback form and keep track of releases via this wiki