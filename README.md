# Guardrails for AI & LLM Agents

<p align="center">
  <img src="https://github.com/user-attachments/assets/5a00d0b4-c15c-4b5d-85d2-dbb269d607ce" width="100%" alt="Deep Agents and Sub Agents" />
</p>

A hands-on study project where I learned and explored how to make Large Language Model (LLM) agents safe, private, and production-ready using **guardrails**. The repository contains a single, end-to-end Jupyter notebook that builds every major class of guardrail from scratch on the **Groq API** through the **LangChain middleware system**.

This project documents my journey from understanding what guardrails are to implementing a fully guarded healthcare assistant that combines fifteen different guardrails into one defense-in-depth stack.

---

## What This Project Covers

A guardrail is any layer of logic that inspects, modifies, or blocks what flows through an LLM agent. In LangChain, guardrails are implemented as **middleware** attached to `create_agent`, running at well-defined checkpoints in the request lifecycle. This project explores all of them.

```
            USER INPUT
                |
   [before_agent]   ->  keyword filter, injection detection, length, topic
                |
   [before_model]   ->  prompt adjustment, call counting, moderation
                |
            LLM CALL
                |
   [wrap_tool_call] ->  tool-argument validation, human approval
                |
            TOOL RUNS
                |
   [after_model]    ->  raw output inspection
                |
   [after_agent]    ->  PII redaction, safety, schema, grounding checks
                |
           USER RESPONSE
```

Middleware runs top-to-bottom on the way in and bottom-to-top on the way out, so the ordering of guardrails is itself a security decision.

---

## Guardrails Implemented

| # | Guardrail | Type | Where it runs |
|---|-----------|------|---------------|
| 1 | Keyword content filter | Deterministic | `before_agent` |
| 2 | Prompt-injection / jailbreak detection | Deterministic + Model-based | `before_agent` |
| 3 | Topical / off-topic relevance | Model-based | `before_agent` |
| 4 | Input length / cost limit | Deterministic | `before_agent` |
| 5 | Built-in PII redaction, masking, blocking | Deterministic | `PIIMiddleware` |
| 6 | Custom regex PII (phone, SSN, Aadhaar) | Deterministic | `PIIMiddleware` |
| 7 | Llama Guard safety classifier (input + output) | Model-based | Custom hook |
| 8 | Model-call and tool-call limits | Deterministic | Built-in middleware |
| 9 | System-prompt-leak protection | Deterministic | `after_agent` |
| 10 | Human-in-the-loop approval | Process | `HumanInTheLoopMiddleware` |
| 11 | Tool-argument validation (block destructive SQL) | Deterministic | `wrap_tool_call` |
| 12 | Model-based output safety | Model-based | `after_agent` |
| 13 | Structured-output schema validation | Deterministic | `response_format` |
| 14 | RAG grounding / hallucination check | Model-based | `after_agent` |
| 15 | Brand-safety / competitor filter | Deterministic | `after_agent` |
| 16 | Self-harm / crisis safe-completion | Deterministic + Model-based | `before_agent` |
| 17 | Observability / logging of guardrail decisions | Utility | `before/after_agent` |

The notebook closes with a **capstone healthcare assistant** that layers most of these guardrails into a single production-style agent.

---

## Tech Stack

- **LangChain** (`langchain`, `langchain-core`) — agent and middleware framework
- **LangGraph** (`langgraph`) — execution graph, checkpointing, human-in-the-loop
- **Groq API** (`langchain-groq`) — fast inference and the Llama Guard safety model
- **Pydantic** — structured-output schema validation
- **Python 3.10+**

Models used in the notebook:

| Role | Model |
|------|-------|
| Main agent | `llama-3.3-70b-versatile` |
| Cheap judge for model-based guardrails | `llama-3.1-8b-instant` |
| Dedicated safety classifier | `meta-llama/llama-prompt-guard-2-86m` |

Model identifiers can change over time. If one stops working, check the current
list at the Groq documentation and update the string in the setup section.

---

## Getting Started

### Prerequisites

- Python 3.10 or newer
- A free Groq API key from the Groq Console

### Installation

```bash
git clone https://github.com/Md-Emon-Hasan/Guardrails-for-AI-and-LLM-Agents.git
cd Guardrails-for-AI-and-LLM-Agents

python -m venv venv
source venv/bin/activate        # on Windows: venv\Scripts\activate

pip install -U langchain langchain-groq langgraph pydantic jupyter
```

### Configuration

Set your Groq API key as an environment variable, or let the notebook prompt you
for it at runtime.

```bash
export GROQ_API_KEY="your_key_here"   # on Windows: set GROQ_API_KEY=your_key_here
```

---

## What I Learned

- A guardrail is simply middleware running at a checkpoint that can inspect, modify, or block traffic. Once that idea is clear, every guardrail follows the same pattern.
- Deterministic guardrails (rules, regex, length checks) and model-based guardrails (LLM judges, classifiers) are complementary. Cheap deterministic checks should run first so you only pay for an LLM judge on inputs that survive.
- PII must be redacted before anything is logged or sent to a third-party model, not after.
- High-impact and irreversible tool calls should require human approval, while lower-risk actions can be validated deterministically on their arguments.
- Output should never be trusted blindly. A final output guardrail (safety, grounding, schema) is essential.
- Loop and cost controls (model-call and tool-call limits) prevent runaway agents and denial-of-wallet abuse.
- Guardrails are never finished. They need observability, measurement, and continuous iteration as new attack patterns appear.

---

## Production Checklist

A summary of the practices explored in this project for shipping guarded agents:

1. Layer deterministic checks before model-based ones to fail fast and control cost.
2. Redact PII before any logging or third-party call.
3. Always include a final output guardrail.
4. Require human approval for irreversible, high-impact tool calls.
5. Cap model and tool calls to prevent runaway loops.
6. Log every guardrail decision and review the firing rate.
7. Use a persistent checkpointer (Postgres or Redis) in production rather than an in-memory one.
8. Keep a labeled test set and re-run it after every guardrail change.
9. Tune thresholds carefully; too strict frustrates users, too loose is unsafe.
10. Treat guardrails as living code that evolves with new threats.

---

## Related Industry Tools

- **Llama Guard** — dedicated content-safety classifier (used in this project).
- **NeMo Guardrails** — guardrail framework from NVIDIA.
- **Guardrails AI** — validation and output-schema library.
- **LangSmith** — tracing and observability for guardrail decisions.

---

## Disclaimer

This repository is an educational study project. The crisis-detection guardrail is intentionally simplified to teach the pattern; a real product should use a trained classifier and be reviewed with qualified professionals. Always validate and adapt guardrails to your own domain, risk profile, and compliance requirements before deploying to production.

---

## Author

**Md Emon Hasan**
- Portfolio: [emonlabs-ai](https://emonlabs-ai.hitechparks.com)
- Email: [emon.mlengineer@gmail.com](mailto:emon.mlengineer@gmail.com)
- LinkedIn: [md-emon-hasan](https://www.linkedin.com/in/md-emon-hasan-695483237/)
- GitHub: [Md-Emon-Hasan](https://github.com/Md-Emon-Hasan)
- Facebook: [Md-Emon-Hasan](https://www.facebook.com/mdemon.hasan2001/)
- WhatsApp: [+8801834363533](https://wa.me/8801834363533)

---

## License

This project is released under the MIT License. You are free to use, modify, and
distribute it with attribution.
