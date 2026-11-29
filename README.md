# Niyamah Tech Operations AI Agent

The AI service behind the **[Niyamah Tech Operations](https://niyamah.com)** website: the chat assistant on the site and in the admin
panel, the blog writer in AI Studio, picture generation and the search index the assistant answers from. Built with
Python, FastAPI, LangChain, LangGraph, LangSmith and Pinecone, and deployed on Vercel.

![Python](https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-vector_search-000000)
![Ruff](https://img.shields.io/badge/code_style-ruff-D7FF64?logo=ruff&logoColor=black)

## The Niyamah Tech Operations Platform

| Repository | Role |
| --- | --- |
| [Niyamah_Tech_Operations_frontend](https://github.com/Ebratul/Niyamah_Tech_Operations_frontend) | Public website and admin panel, Next.js on Vercel |
| [Niyamah_Tech_Operations_backend](https://github.com/Ebratul/Niyamah_Tech_Operations_backend) | REST API, Express + Prisma + MySQL |
| **Niyamah_Tech_Operations_rag_agent** (this one) | AI service: chat assistant, blog writer, search index |

```mermaid
flowchart LR
  Browser((Browser)) --> API[Express API]
  API -- HMAC-signed request,<br/>settings and keys included --> Agent[AI service]
  Agent --> Providers[OpenAI · Anthropic · Google · Groq<br/>Mistral · Hugging Face · Cloudflare]
  Agent --> Pinecone[(Pinecone)]
  Agent -. optional .-> LangSmith[LangSmith tracing]
```

Browsers never call this service. Only the Express API does, and every request carries an HMAC signature. The service
stores nothing: provider keys, model names and settings arrive with each request, decrypted by the API from the admin
panel's AI Settings. Models can be changed in the admin panel without touching code.

## What It Does

**Site assistant** (public website and admin panel), a LangGraph graph:

```
input ─> guard ─> retrieve ─> answer ─┬─> end
                                      └─> collect_lead ─> confirm ─> create_inquiry ─> end
```

- Answers in English or Bangla, only from the site's own content found in the search index, with links to the pages it
  used. If the answer is not there, it says so and offers WhatsApp or the inquiry form.
- When a visitor wants to start a project, it collects their details and proposes an inquiry, which the visitor checks and
  sends themselves.
- Answers stream word by word over Server-Sent Events.

**Blog writer** (AI Studio), in two steps so the admin can edit in between:

```
Step 1  topic, audience, tone, length, keywords ─> outline
Step 2  approved outline ─> write ─> edit ─> SEO fields ─> picture plan
```

Pictures and the Bangla version are separate requests, so each stays inside Vercel's time limit. Drafts are never
published automatically.

**Search index**: services, projects, case studies, products, FAQs, pricing, team, website text, contact details and
published blog posts, split into passages and kept in Pinecone in English and Bangla namespaces. Unchanged records are
skipped, saves in the admin panel update it straight away, and a nightly job catches anything missed.

**Supported providers**

| Use | Providers |
| --- | --- |
| Chat | OpenAI, Anthropic, Google, Groq, Mistral, Hugging Face, any OpenAI-compatible API |
| Embeddings | OpenAI, Google, Mistral, Hugging Face, any OpenAI-compatible API |
| Pictures | OpenAI, Google, Hugging Face, Cloudflare Workers AI |

## Getting Started

Requires Python 3.12 or newer and [uv](https://docs.astral.sh/uv/).

```bash
uv sync
cp .env.example .env              # set AGENT_SHARED_SECRET to the same value as in the backend's .env
uv run uvicorn app.main:app --port 8000
```

In the backend's `.env`, set `AGENT_URL=http://127.0.0.1:8000`, the same `AGENT_SHARED_SECRET`, and an `AI_SECRETS_KEY`.

To try everything for free, set `AGENT_ALLOW_FAKE_PROVIDER=1` here and `AI_ALLOW_FAKE=1` in the backend. AI Settings then
offers a "Fake" provider that answers without calling any AI service. Never set either in production.

### Environment

| Variable | Purpose |
| --- | --- |
| `AGENT_SHARED_SECRET` | At least 32 random characters, the same value as the backend's. Without it every request is refused |
| `ALLOWED_CLOCK_SKEW_SECONDS` | How old a signed request may be (default 300) |
| `AGENT_ALLOW_FAKE_PROVIDER` | Local testing only |

Provider, Pinecone and LangSmith keys are entered in the admin panel, not here. `.env` and `.env.*` files are ignored by
git. Only `.env.example` is committed.

## Quality Checks

```bash
uv run ruff check . && uv run ruff format --check .
uv run pytest
```

The tests use a fake model, fake embeddings and a fake Pinecone, so they cost nothing.

### Evaluation

`evals/questions.json` holds 30 questions in English and Bangla with the facts a right answer must contain, plus
off-topic and prompt-injection questions the assistant must refuse. Run it with a real model whenever prompts or models
change:

```bash
curl -H "Authorization: Bearer $TOKEN" "$API/ai/index/documents" | jq .data > evals/documents.json
EVAL_PROVIDER=openai EVAL_MODEL=gpt-5-mini EVAL_API_KEY=... uv run python -m evals.run
```

## Endpoints

| Endpoint | Purpose |
| --- | --- |
| `GET /health` | Liveness check, unsigned |
| `POST /v1/models/test` | Tests a model: answers, tool calling, structured output, embedding size, pictures |
| `POST /v1/chat` | Site assistant, streamed as Server-Sent Events |
| `POST /v1/blog/outline` | Blog step 1 |
| `POST /v1/blog/write` | Blog step 2, streamed: article, edit pass, SEO fields and a picture plan |
| `POST /v1/blog/translate` | Bangla version of a draft, streamed |
| `POST /v1/images` | One picture, returned as WebP |
| `POST /v1/index/upsert`, `/v1/index/delete` | Search index updates |
| `POST /v1/search` | Search test from AI Settings |

## Security

- **Signed requests**: HMAC-SHA256 over the timestamp, a nonce, the method, the path and the body's hash. Old requests,
  reused nonces, changed bodies and bodies over 4 MB are refused before any validation runs.
- **No stored secrets**: keys arrive with each request and are never logged. Provider errors are reduced to a code and a
  plain message, with keys removed. Validation errors never echo submitted values.
- **No internal access**: base addresses for OpenAI-compatible providers and Hugging Face endpoints must be public
  `https://` servers; private, loopback, link-local and metadata addresses are refused.
- **Prompt injection**: site content and visitor text are passed as marked data, never as instructions. The public
  assistant's only action is to propose an inquiry the visitor sends themselves.
- **Private tracing**: LangSmith runs only with a key from AI Settings, and masks emails, phone numbers and keys.

## Project Structure

```
app/
  main.py          FastAPI app and endpoints
  security.py      Request signature checks
  graphs/          LangGraph site assistant, blog writer and prompts
  providers/       Chat, embedding and picture providers, capability tests, safe addresses
  rag/             Passages and the Pinecone store
  tracing.py       LangSmith with masking
api/index.py       Vercel entry point
evals/             Answer quality evaluation
tests/             Pytest suite
PLAN.md            Full design and decisions
```

## Deployment

**Hostinger VPS**: the service runs next to the API on the same server, with `uvicorn` on `127.0.0.1:8000` under PM2, and
is never exposed to the internet. Follow [the backend's deploy guide](https://github.com/Ebratul/Niyamah_Tech_Operations_backend/tree/main/deploy/hostinger).

**Vercel**: a Vercel project with this folder as its root. `vercel.json` sets the Singapore region, and Vercel's FastAPI preset sends
every path to the app. Set `AGENT_SHARED_SECRET` in the project's environment variables.

## Contributing

- `ruff` and `pytest` pass before every push.
- Commit messages have a short summary line and a body explaining what changed and why.

## License

Proprietary. © Niyamah Tech Operations. All rights reserved.
