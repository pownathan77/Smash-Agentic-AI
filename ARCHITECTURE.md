# Architecture

This document describes how Smash Agentic AI is structured and why. It is a design doc: sections marked **(planned)** are not built yet.

## 1. Goals and constraints

- A genuinely agentic loop (not one-shot RAG) using open-source LLMs.
- Measurable accuracy, including behavior when sources conflict.
- Realistic deployment shape: a lightweight app machine calling a separate GPU machine.
- No private network details or secrets in the repo.
- Runs on consumer hardware: a small CPU-only mini-PC (16 GB RAM) for the app, and a GPU workstation (24 GB VRAM) for inference.

## 2. System overview

```mermaid
flowchart TB
    User((User)) --> UI

    subgraph APP["App machine (mini-PC, CPU only)"]
        UI[Streamlit UI<br/>prompt + reasoning trace + answer]
        Guard[Scope guard<br/>Smash-only router]
        Agent[Agent loop controller]
        T1[Tool: search_wiki]
        T2[Tool: search_notes]
        T3[Tool: compare_sources]
        VS[(Vector store<br/>local, persisted)]
        Emb[Embedding model<br/>small, CPU]
        Log[(Structured JSON logs)]
        Eval[Eval harness<br/>DeepEval]
        UI --> Guard --> Agent
        Agent --> T1 & T2 & T3
        T1 & T2 --> VS
        VS --- Emb
        Agent --> Log
        Eval --> Agent
    end

    subgraph GPU["Inference machine (GPU workstation)"]
        Proxy[Auth proxy<br/>bearer token check]
        Server[LLM server<br/>OpenAI-compatible API]
        Proxy --> Server
    end

    Agent -- "chat + tool-call requests" --> Proxy
    Eval -- "judge requests" --> Proxy
```

## 3. Components

### 3.1 Agent loop

Hand-written (no agent framework) so every step is explicit and loggable.

```
receive question
  -> scope guard (reject non-Smash)
  loop (max N steps):
      model decides: call a tool OR produce final answer
      if tool call: validate arguments, run tool, append observation
      log step (tool, latency, tokens, result size, errors)
  -> final answer with source attributions
```

Design rules:
- **Step cap and timeout** on every run, so a confused model can't loop forever.
- **Tool arguments are validated** before execution. Malformed tool calls from small models are expected; the loop retries once with an error message, then falls back to answering with what it has.
- **The reasoning trace shown in the UI** is the sequence of tool calls and observations plus the model's brief stated rationale per step. It is a faithful record of what happened, not a post-hoc story.

### 3.2 Tools

| Tool | Purpose |
|---|---|
| `search_wiki(query, filters)` | Retrieve chunks from Source A (SmashWiki) |
| `search_notes(query, filters)` | Retrieve chunks from Source B (SME notes) |
| `compare_sources(topic)` | Given a topic, retrieve from both and return the claims side by side with metadata, so conflicts are explicit instead of implicit |
| *(planned)* `frame_data(character, move)` | Structured lookup against a SQL table for numeric facts, which are error-prone in vector search |

### 3.3 Knowledge sources and ingestion

- **Source A (SmashWiki):** scraped locally with a polite crawler (respects robots.txt, rate-limited, identifies itself). Text only. The scraped content and index are git-ignored; `scripts/build_corpora.py` rebuilds them.
- **Source B (SME notes):** Markdown files authored by me, with front matter:

```yaml
id: notes-0042
topic: <topic>
claim_type: mechanic | matchup | opinion | correction
game_version: <version this was verified against>
last_verified: <date>
contested: true | false
```

- **Chunk metadata (both sources):** `source`, `doc_id`, `section`, `url` (for A), `retrieved_at`, `game_version`, `license`.
- **Conflict labels do not live in the corpora.** Seeded conflicts are recorded in a separate eval manifest so the agent can't "see" them.

### 3.4 Conflict-handling policy (default, to be tuned by evaluation)

1. If both sources agree: answer, cite both.
2. If they disagree and versions differ: prefer the claim verified against the newer game version, and say so.
3. If they disagree on the same version: present both with attribution, state which is better supported and why, and flag uncertainty.
4. If `contested: true`: always present as a contested opinion, never as fact.

This policy is itself a hypothesis: the evaluation tests whether the agent follows it and whether following it produces better answers.

### 3.5 Scope guard

A lightweight classifier step (small prompt or rules plus model) runs before the agent. The eval set includes clearly off-topic prompts **and** near-misses (other fighting games, general gaming questions) so over- and under-blocking are both measured.

### 3.6 Evaluation harness

- DeepEval test cases generated from the golden dataset.
- Metrics: faithfulness, answer relevancy, contextual precision/recall, tool-call correctness, plus custom rubrics for conflict handling and source attribution.
- **Judge independence:** the judge model should differ from the agent model where possible, to avoid self-preference bias.
- **Judge calibration:** a hand-labeled sample is scored by both me and the judge; agreement is reported with each release.
- **Run record:** every eval run stores model names and quantizations, prompts version, corpus version, and git commit.

### 3.7 Observability

Structured JSON lines, one per step:

```json
{"run_id": "...", "step": 2, "event": "tool_call", "tool": "search_notes",
 "latency_ms": 412, "model": "<name>", "tokens_in": 0, "tokens_out": 0,
 "error": null}
```

- Local files with rotation; no external service required.
- **Redaction:** never log the API key, auth headers, or full URLs of the inference host. Log a symbolic name (e.g. `inference_primary`).
- Format is compatible with shipping to a log platform later.

### 3.8 Configuration

All environment-specific values come from environment variables loaded from a git-ignored `.env`. Code only references names:

```
INFERENCE_BASE_URL, INFERENCE_API_KEY, AGENT_MODEL, JUDGE_MODEL
```

Swapping between a small CPU model, the GPU server, or a hosted API is a config change, not a code change.

## 4. Network and security

The app machine and the inference machine are on a private home network. The goal is that the inference service is reachable only by the app machine, requires a secret, and is never reachable from the internet.

### 4.1 Threat model (home-lab scale)

- **In scope:** another device on the LAN (or a compromised one) using the model server; accidental exposure through router settings; secrets leaking via git history, logs, or screenshots.
- **Out of scope:** nation-state attackers, physical access, compromise of the OS itself.

### 4.2 Recommended pattern

1. **Model server stays on loopback.** The LLM server listens on `127.0.0.1` only. Many local model servers (including Ollama) have **no built-in authentication**, so an API "key" doesn't exist unless something in front enforces it.
2. **An auth proxy is the only network-facing listener.** A small reverse proxy checks a bearer token and forwards to the loopback server. Illustrative Caddy configuration (verify against current Caddy docs):

```
http://:<proxy-port> {
    @unauth not header Authorization "Bearer {env.INFERENCE_API_KEY}"
    respond @unauth 401
    reverse_proxy 127.0.0.1:<model-server-port>
}
```

3. **Firewall scoped tightly.** On the inference machine, allow the proxy port inbound only from the app machine's address, only on the Private network profile. Nothing else is opened.
4. **Stable addresses.** Reserve DHCP addresses for both machines so the firewall rule doesn't silently break or widen.
5. **No port forwarding.** Never forward the proxy or model-server port on the router. If remote access is ever needed, use a private overlay network (for example Tailscale or WireGuard) or an SSH tunnel, not a public port.
6. **Transport.** On a trusted home LAN, plain HTTP with a bearer token is an accepted tradeoff. If a token would cross anything less trusted, put TLS in front (or use the overlay network, which encrypts traffic).

### 4.3 Secrets and repo hygiene

- `.env` is in `.gitignore`; `.env.example` contains placeholders only.
- Generate the API token randomly (long, high-entropy). Never reuse a password.
- Add a secret scanner (for example `gitleaks`) as a pre-commit hook and in CI.
- If a secret is ever committed, **rotate it**. Deleting the commit isn't enough because git history keeps it.
- Keep real hostnames, IP addresses, and MAC addresses out of docs, issues, code comments, and test fixtures. Use placeholders like `<inference-host>`.
- Review screenshots and terminal captures before publishing: Streamlit sidebars, error traces, and network settings pages often show hostnames or addresses.
- Eval outputs and logs are git-ignored by default; publish curated result tables instead.

### 4.4 Other hardening

- Bind the Streamlit app to localhost unless a LAN demo is intended; don't expose it publicly.
- Set request timeouts and a concurrency limit on the proxy so a bug in the agent loop can't saturate the GPU.
- Keep the model server and OS updated.
- No client or employer data on either machine in this project.

## 5. Hardware and model sizing

| Role | Hardware class | Notes |
|---|---|---|
| App machine | 8-core CPU, 16 GB RAM, no discrete GPU | UI, agent loop, vector store, embeddings, eval harness |
| Inference machine | GPU workstation, 24 GB VRAM, 64 GB RAM | Quantized mid-size model for the agent; a different model for judging |

Model names and quantizations are pinned in config and written to every log and eval record. Candidate models are compared on the same question set (tokens per second, memory use, tool-call parse rate) before one is chosen.

## 6. Repository layout (planned)

```
smash-agentic-ai/
  README.md
  ARCHITECTURE.md
  .env.example
  .gitignore            # .env, data/, logs/, eval_outputs/
  app/
    ui.py               # Streamlit
    agent.py            # loop controller
    tools.py
    guard.py
    llm_client.py       # OpenAI-compatible client, config-driven
    logging_utils.py
  corpora/
    notes/              # SME notes (authored, committed)
  scripts/
    build_corpora.py    # scrape wiki + build indexes (local only)
  eval/
    golden/             # questions + expected answers
    manifest_conflicts.json
    run_eval.py
    calibrate_judge.py
  data/                 # git-ignored: scraped text, indexes
```

## 7. Phases

| Phase | Deliverable | Done when |
|---|---|---|
| 0 | Skeleton + remote inference smoke test | App machine gets a completion from the inference machine through the proxy, and a request without the token is rejected |
| 1 | Vertical slice | One tool, one loop, one logged run, visible in UI |
| 2 | Corpora | Wiki and notes indexed with full provenance metadata |
| 3 | Evaluation | Golden dataset v1, DeepEval baseline, judge-vs-human agreement number |
| 4 | Behavior | Conflict policy, scope guard measured, reasoning trace in UI |
| 5 | Stretch | Frame-data SQL tool, model routing, permissioned extra corpora |

## 8. Open questions

- Best chunking strategy for wiki pages vs. short notes (separate strategies per source?).
- Whether `compare_sources` should be a tool the model chooses or a retrieval mode the loop applies on certain query types.
- Whether the judge needs to be larger than the agent model to be reliable, or whether calibration is enough.
