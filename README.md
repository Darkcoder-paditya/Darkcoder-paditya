# Prashant Aditya

I build LLM systems in Python: retrieval, multi-model judging and agents, plus the tracing and tests that show whether they work.

Software Engineer at GSPANN, Gurugram. B.Tech in Information Technology, IIT (BHU) Varanasi, 2024. [LinkedIn](https://linkedin.com/in/prashant-aditya-48a9a6208)

## Sift

[Sift](https://github.com/prashant-aditya/Sift) is a self-hosted research engine. Ask a question and it searches the web, arXiv, Hacker News, Stack Overflow and Wikipedia in parallel, streams back an answer with numbered citations, and adds what it found to a knowledge graph.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/prashant-aditya/Sift/frontend/frontend/docs/screenshots/01-landing-dark.png">
  <img alt="Sift's home page: a question box with a choice of depth and sources" src="https://raw.githubusercontent.com/prashant-aditya/Sift/frontend/frontend/docs/screenshots/01-landing-light.png">
</picture>

- **Agents with hard limits.** In Deep research the model proposes each step and code decides whether it runs, within 8 steps and 150 seconds.
- **Hybrid retrieval.** BM25 and vector search pick the passages the answer is written from.
- **Fallback on every model call.** If Gemini fails or stays silent for 8 seconds, a second model takes over.
- **Tracing built in.** In development, each request and background task records its prompts, tokens, timings and cost.

Code: [backend](https://github.com/prashant-aditya/Sift/tree/backend) (FastAPI, Celery, Redis, ChromaDB, PostgreSQL) · [frontend](https://github.com/prashant-aditya/Sift/tree/frontend) (Next.js) · [trace viewer](https://github.com/prashant-aditya/Sift/tree/traces-frontend)

## At work

**LLM compliance service.** I built it alone, and it had four production releases in 2026. It checks generated product copy against each brand's own rules. Several models judge the copy in parallel, another picks the best rewrite without seeing which model wrote it, and plain code makes the final checks. It has 765 tests.

**Faster by removing things.** I measured what each layer of that pipeline contributed and deleted the ones that didn't earn their place. Correcting a product description now takes about half the time and a third of the cost.

**LLM observability.** I built tracing for a large content platform that follows every model call across five SDKs, with tokens and cost for each step.

## How I work

- **Measure, then decide.** Traces, costs and replays of real runs settle design arguments.
- **Simplest thing that works.** A layer stays only if the data shows it helps.
- **AI-assisted.** I use Claude Code heavily, with my own hooks, skills and review agents.

## Tools

- **Backend:** Python, FastAPI, Flask, Celery, Pydantic
- **LLM:** Claude, GPT and Gemini APIs, structured outputs, RAG, agents, evals
- **Data:** PostgreSQL, MongoDB, Redis, ChromaDB
- **Shipping:** Docker, GitHub Actions, AWS

LeetCode Knight, 1,200+ problems solved.
