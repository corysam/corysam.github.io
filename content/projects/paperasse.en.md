---
name: Paperasse
role: Personal project — design & development
description: "A RAG assistant that answers French micro-entrepreneurs' administrative questions from the official Entreprendre.Service-Public sheets, cites its sources and declines out-of-scope questions."
mission: "Build, end to end, an LLM service the way production expects it: live, measured against an evaluation set, and with every component something I can explain."
problem: "Answers to micro-entrepreneur questions (VAT, invoicing, business property tax, combining it with a salaried job…) are scattered across hundreds of official sheets. A general-purpose chatbot answers confidently, but without sources and sometimes with wrong thresholds: for admin matters, an unsourced answer is worthless."
method: "Ingestion of the official « Entreprendre » XML feed (DILA, open licence) and selection of the sheets relevant to micro-entrepreneurs. Chunking by sheet section, bge-m3 embeddings via Ollama, storage in PostgreSQL + pgvector. Hybrid search written in SQL: vector similarity plus French full-text search, then result fusion. Generation with Mistral Small, streamed (Next.js + Vercel AI SDK), citing the source sheets and explicitly declining out-of-scope questions. Every request is traced in Langfuse (cost, latency, tokens). Docker + Caddy deployment on a VPS. Built with Claude Code under a strict rule: I write the core (chunking, retrieval, prompt, evaluations), the AI handles the plumbing (parsing, UI, deployment)."
result: "Live. 96% correct answers on a 47-question evaluation set built from real cases: direct, multi-source, colloquially worded and out-of-scope questions. Cost and latency of every request tracked in Langfuse. Next step: running the evaluations in CI."
links:
  - label: Try Paperasse
    href: https://paperasse.duckdns.org/
---
