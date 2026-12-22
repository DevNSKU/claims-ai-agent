# Claims AI Agent with RAG: Project Scope

**Covers:** P1 (Backend, due 2027-02-15) and P2 (AI Engineering, due 2027-03-01). One project in depth.
**Ship date:** public on GitHub by **2027-02-15**
**Repo:** `DevNSKU/claims-ai-agent` (personal account, public)
**Data:** generic synthetic data only. No real, customer or employer data.

## What it does

A backend service for a generic insurance-style claims workflow.
- Users log in and manage claims (create, list, view, update status).
- Users ask questions about a claim. The service answers with a RAG pipeline over synthetic policy documents and cites the source chunks.
- One agent step: the model chooses a tool to call. For example, it checks a claim against the policy rules and returns covered, not covered or needs review, with its reasons.
- The RAG pipeline has an evaluation suite with tracked metrics.
- An MCP server exposes the claims tools `search_policy` and `get_claim_status` to any MCP client.

## Stack

FastAPI, PostgreSQL + pgvector, SQLAlchemy + Alembic, JWT auth, pytest, Docker + docker-compose, MCP Python SDK. Pick the LLM and embedding provider in week 1 and keep both behind a config setting.

## API (first cut)

| Method | Path | Purpose |
|---|---|---|
| POST | `/auth/register`, `/auth/login` | Users, JWT tokens |
| POST/GET/PATCH | `/claims`, `/claims/{id}` | Claims CRUD + status |
| POST | `/documents` | Ingest a policy doc: chunk, embed, store in pgvector |
| POST | `/claims/{id}/ask` | RAG answer with citations |
| POST | `/claims/{id}/assess` | Agent step: tool call to check coverage |
| GET | `/health` | Liveness |

**MCP server tools:** `search_policy(query)` returns the top policy chunks with sources. `get_claim_status(claim_id)` returns status and last update. Both reuse the same service layer as the API (no duplicated logic).

## Who builds what

| AI drafts | I write myself |
|---|---|
| This scope, folder structure | API endpoints |
| Boilerplate, config, Dockerfile, compose | DB models + migrations |
| Test case lists and test scaffolds | Retrieval: chunking, embedding, search, re-ranking |
| MCP server wrapper | MCP tool logic + wiring to the service layer |
| Synthetic data generator, README | Agent / tool-calling step |
| Evaluation harness scaffold | Eval metrics logic + reading the results |

Rule: if AI wrote it, I read every line before committing it.

## RAG evaluation

- Golden set: about 30 synthetic questions, each with expected source chunks and a reference answer.
- Retrieval metrics: hit rate@k and MRR.
- Answer metrics: groundedness (is the answer supported by the cited chunks?) and correctness against the reference answer.
- Run with `pytest` or a `make eval` target. Results table goes in the README.

## Milestones (Mon-Sun weeks)

1. **Dec 21-27:** Freeze scope. Create the repo, skeleton, Docker compose with Postgres + pgvector, `/health`.
2. **Dec 28-Jan 3:** User + claim models, Alembic migrations, JWT auth.
3. **Jan 4-10:** Claims CRUD + pytest coverage. Synthetic data generator.
4. **Jan 11-17:** Document ingestion: chunk, embed, store.
5. **Jan 18-24:** Retrieval + `/ask` with citations.
6. **Jan 25-31:** Golden set + eval harness. First metrics baseline.
7. **Feb 1-7:** Agent step `/assess` with one tool. MCP server with `search_policy` + `get_claim_status`. Tests.
8. **Feb 8-14:** Improve retrieval using the eval results. README, architecture diagram, demo recording.
9. **Feb 15:** v1 complete. Tag the `v1.0.0` release. (Repo is public from 2026-12-22.)

## Done means

- `docker compose up` runs the whole stack from a clean clone
- Tests pass. The eval runs and its results are in the README.
- README covers setup, architecture, API, eval results and design trade-offs
- A short demo video or GIF, including an MCP client calling both tools
- I can explain every core file without notes

## Out of scope

Frontend UI, real document OCR, multi-tenant setup, cloud deployment (stretch goal only), more than one agent tool, MCP tools beyond the two listed. A second AI project only if time allows after Feb 15.

## Risks

- **Research rabbit holes:** timebox library choices to 1 day each.
- **Holiday weeks slip:** weeks 1-2 are the smallest on purpose.
- **Eval keeps growing:** 30 questions is enough for v1.
- **Week 7 is heavy (agent + MCP):** if it slips, MCP moves to Feb 15-Mar 1, still inside the P2 deadline.
