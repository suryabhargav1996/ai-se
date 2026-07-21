# AI Engineer Roadmap — LLM/Agentic Track

Built for: SDE2, 8 years Java/backend/infra experience, rusty math, 5-7 hrs/week.
Target: production-grade AI engineer (LLM applications, RAG, agents), not research scientist.

Your edge is that you already know how to build reliable, scalable backend systems. Most people learning this stack are strong at ML and weak at systems — you're the opposite, and that's the harder half to learn. This plan treats the LLM as a new kind of unreliable, expensive, latency-heavy remote service that your systems instincts already know how to wrap: cache it, retry it, observe it, test it, version it. Python is unavoidable for this ecosystem — nearly every library, model API SDK, and eval tool assumes it — but wherever it makes sense you'll wrap the AI logic behind services you build in Java, which doubles as portfolio proof that you can ship this in a real production stack.

Total length: ~22 weeks at 5-7 hrs/week (~130 hours). Each phase ends with something working, not just notes.

---

## Phase 0 — Python-for-AI + Math Refresher (2 weeks)

Goal: enough Python/PyTorch fluency and enough math intuition to not be lost in Phase 1. This is not a full math course — just the pieces that show up constantly in LLM work.

Math to refresh (intuition over derivation):
- Vectors, dot product, cosine similarity — this *is* how embedding search works
- Matrix multiplication — this *is* what a neural network layer does
- Probability basics, softmax, cross-entropy loss — this *is* how a model decides "next token"
- Derivatives and the chain rule, just enough to follow "gradient descent nudges weights to reduce loss"

Resources:
- [3Blue1Brown — Essence of Linear Algebra](https://www.3blue1brown.com/topics/linear-algebra) and [Neural Networks series](https://www.3blue1brown.com/topics/neural-networks) — best visual intuition available, ~4 hrs total
- Python: if you know Java well, a weekend with the official Python tutorial plus NumPy's quickstart is enough; don't over-invest here

Practical: write a from-scratch cosine-similarity search over ~20 sentences using only NumPy (no libraries). This is the "hello world" of everything in Phase 3.

---

## Phase 1 — How LLMs Actually Work (3-4 weeks)

This is the deep-understanding phase. Skipping it means you'll forever treat the model as a black box you can't reason about when things go wrong in production — which they will.

Topics: tokenization (BPE), embeddings, self-attention and multi-head attention, positional encoding, the transformer block, pretraining vs. fine-tuning vs. RLHF (conceptual level), context windows, sampling (temperature, top-k, top-p).

Core resource: [Andrej Karpathy — Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) (free, YouTube). Do the micrograd, makemore, and "Let's build GPT" lectures in full, typing the code yourself rather than copy-pasting. This alone will put you ahead of most people who call themselves AI engineers, because you'll have built attention and backprop with your own hands instead of just importing them.

Supplement: Sebastian Raschka's *Build a Large Language Model (From Scratch)* — good as a reference book alongside Karpathy's videos, not a replacement.

Practical: implement a tiny decoder-only transformer in PyTorch and train it on a small text corpus (Karpathy's Shakespeare exercise is fine, or swap in your own corpus — e.g. Java documentation — for fun). Confirm you can explain, without notes, what happens to a token from input to output logits.

---

## Phase 2 — Prompt Engineering & LLM APIs (2 weeks)

Topics: API mechanics (system/user/assistant roles, streaming, structured outputs/JSON mode), tool use / function calling, prompt patterns (few-shot, chain-of-thought, ReAct), context management, cost and latency tradeoffs between models.

Resources: [Anthropic's prompt engineering docs](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview), Claude API docs for tool use.

Practical: build a CLI tool (Python) that calls the Claude API with tool-calling to do something real — e.g. a "codebase Q&A" tool that can read files and answer questions about a repo, using tool calls for file access instead of stuffing everything into context.

---

## Phase 3 — RAG (Retrieval-Augmented Generation) (3 weeks)

This is where your backend instincts pay off directly — a RAG system is a search/indexing system with an LLM bolted on the front, and you've built search/indexing systems before.

Topics: embedding models, chunking strategies, vector databases (start with pgvector since it's just Postgres — the most natural fit for you — then look at Chroma or Weaviate), hybrid search (BM25 + vector), reranking, evaluating retrieval quality separately from generation quality.

Resources: pgvector docs, [DeepLearning.AI's short RAG courses](https://www.deeplearning.ai/short-courses/) (free, 1-2 hrs each, very practical).

Practical: build a RAG system over a real document set you care about (your own notes, a product's internal docs, or a set of PDFs) with source citations in every answer. Then deliberately break it — ask questions the docs don't answer — and see how it fails. Add a basic retrieval eval (e.g. "does the top-3 chunk actually contain the answer" over 20 hand-written questions).

---

## Phase 4 — Agents (3-4 weeks)

Topics: the agent loop (observe → think → act → repeat), ReAct-style reasoning, planning, memory (short-term/conversation vs. long-term/persisted), multi-agent handoffs, guardrails.

Build the agent loop from scratch first — a while-loop that calls the model, checks if it requested a tool, executes the tool, feeds the result back — before reaching for a framework. Understanding the loop is what separates "I used LangGraph" from "I understand agents." Then pick up [LangGraph](https://www.langchain.com/langgraph) (currently the most production-proven framework for stateful, checkpointed agents) to see how a mature framework handles the same problem with durability and human-in-the-loop support.

Practical: build an agent with 3-4 real tools (file read/write, web search, code execution in a sandbox) that completes a multi-step task end to end — e.g. "research a topic and write a summary doc" or "find and fix a failing test in a small repo." Then rebuild the same agent in LangGraph and compare what the framework bought you.

---

## Phase 5 — Evaluation, Observability & Production (2-3 weeks)

This phase is the one most "AI engineers" skip, and it's the one that matches your actual professional strength.

Topics: LLM evals (golden datasets, LLM-as-judge, regression testing so prompt changes don't silently break things), tracing/observability (treat every LLM call like a traced backend request — latency, cost, token counts, input/output), prompt injection and guardrails, caching strategies, cost/latency optimization (streaming, batching, model routing/cascading between cheap and expensive models).

Practical: add real instrumentation to your Phase 3/4 systems — structured logging or tracing for every LLM call, a small eval suite (20-30 test cases) that runs in CI-style fashion and flags regressions, and a cost/latency dashboard. This is the piece that turns a weekend project into something you'd defend in a system design interview.

---

## Phase 6 — Fine-Tuning & Model Customization (2 weeks, lighter)

Topics: when fine-tuning beats RAG/prompting (and when it doesn't — usually it doesn't), LoRA/QLoRA conceptually, embedding fine-tuning.

Practical: fine-tune a small open model (e.g. via Hugging Face + LoRA) on a narrow task using an existing open dataset. The goal is to have done it once, not to become a fine-tuning specialist — for an AI engineer (vs. researcher), this is a tool you reach for rarely.

---

## Phase 7 — Capstone (3-4 weeks)

Combine everything into one deployable project: an agent with RAG, tool use, evals, and observability, wrapped in a real service. Given your background, wrap the Python AI logic behind a Java API layer and deploy it (Docker/k8s if you want the full infra story) — this is the project that proves "AI engineer who can actually ship," which is rarer than either half alone.

Ideas: an internal engineering assistant (RAG over your team's docs + code-search tool + Slack-style interface), or a customer-support agent with escalation logic and full tracing.

---

## Core Resources Summary

- [Andrej Karpathy — Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) — free, the single highest-leverage resource for deep understanding
- *AI Engineering: Building Applications with Foundation Models* by Chip Huyen — written specifically for this role (not research), covers prompting/RAG/fine-tuning/agents/evals; early-release ebook available now, full release Dec 2026
- [Anthropic prompt engineering docs](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview)
- [DeepLearning.AI short courses](https://www.deeplearning.ai/short-courses/) — free, 1-2 hrs each, good for RAG/agents specifics
- [LangGraph docs](https://www.langchain.com/langgraph) — for the agent framework phase
- pgvector docs — for RAG, natural fit given Postgres familiarity

## Suggested weekly rhythm (5-7 hrs)

Two 2-2.5 hr sessions for hands-on building, one ~1.5 hr session for the conceptual material (videos/reading) that feeds the next build. Always end a session with something running, even if small — momentum matters more than coverage.