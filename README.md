# Smash Agentic AI

An agentic AI assistant for **Super Smash Bros. Ultimate**, built from scratch on open-source LLMs, with a measurable approach to accuracy.

I'm a Senior Consultant who now manages a dev team but started as an engineer. I understand agentic loops, RAG, and faithfulness conceptually and from client work. This project is where I build and measure all of it myself, end to end, on a domain where I can act as the subject-matter expert: I have 3,000+ hours in Smash Ultimate and used to play competitively.

> **Status:** early development. See the [roadmap](#roadmap). Results will be added here as they exist, not before.

## What makes this project different

Most RAG demos stop at "it answered." This one is built around three questions:

1. **Is it really agentic?** A looped plan → act → observe → decide process with explicit tools, and a UI that shows each step, instead of one-shot retrieval.
2. **What does it do when sources disagree?** Two knowledge sources are used on purpose, and they differ in places. The agent has to notice, attribute, and resolve conflicts, and the evaluation checks that it does.
3. **Can I trust the evaluation itself?** I'm the SME, so I validate the AI's accuracy and the accuracy of the tests that grade it, including how well the LLM judge agrees with my own labels.

## Architecture at a glance

A lightweight machine runs the app and calls a separate, more powerful machine for LLM inference, the way a real deployment separates app tier from model-serving tier.

```mermaid
flowchart LR
    subgraph app["App machine (mini-PC)"]
        UI[Streamlit UI] --> Agent[Agent loop]
        Agent --> Tools[Tools: wiki search, notes search, compare]
        Tools --> VS[(Local vector store)]
        Agent --> Logs[(Structured logs)]
        Eval[Eval harness: DeepEval]
    end
    subgraph gpu["Inference machine (GPU workstation)"]
        Proxy[Auth proxy] --> LLM[Local LLM server]
    end
    Agent -- "HTTP, bearer token, LAN-only" --> Proxy
    Eval -- "judge calls" --> Proxy
```

Full design, including the network and security model, is in [ARCHITECTURE.md](ARCHITECTURE.md).

## Knowledge sources

| Source | What it is | License / ownership |
|---|---|---|
| **A: SmashWiki** | Community-written encyclopedic text, scraped locally | Text is CC BY-SA 3.0. The agent attributes and links the source page. The scraped corpus is **not** redistributed in this repo; scripts rebuild it. |
| **B: SME notes** | My own notes in my own words: competitive practice, matchup knowledge, and places where I believe the wiki is simplified or outdated | Original work by the author. |

The sources conflict in places by design. Each chunk carries metadata (source, page or note ID, retrieval date, game version, license) so the agent can reason about provenance.

*Not affiliated with or endorsed by Nintendo or SmashWiki.*

## Evaluation

- **Framework:** [DeepEval](https://github.com/confident-ai/deepeval) with an LLM-as-a-judge running on the inference machine.
- **Golden dataset:** hand-written by me as the SME, with question categories for: agreeing sources, conflicting sources, multi-step tool use, off-topic refusals, near-miss off-topic questions, and unanswerable questions.
- **Metrics:** faithfulness, answer relevancy, contextual precision/recall, tool-call correctness, plus custom rubrics for conflict handling and source attribution.
- **Judge calibration:** I hand-label a sample and report judge-vs-human agreement.
- **Operational metrics:** per-step latency, tokens per second, and error rates are logged for every run.

### Known limitations (stated up front)

- **Author overlap.** I write both the SME notes and the golden questions. That risks the test measuring "can it retrieve my notes" instead of general knowledge. Mitigations: a held-out question set not derived from the notes, plus questions the notes deliberately don't cover. Conflict cases are seeded and labeled in a separate manifest the agent never sees.
- **Single-author ground truth.** My expertise is deep but personal, and some competitive opinions are contested. Contested items are tagged as such.
- **Small local models.** Results reflect the specific models and quantizations recorded in each run's log, not "AI" in general.

## Observability

Every run writes structured JSON logs: run ID, step number, tool called, latency, token counts, model name and quantization, and any exception. Logs stay on disk locally. In production these would feed a platform like Splunk or Dynatrace; the format is designed to make that a configuration change.

## Quick start

> Placeholders below are intentional. Real hostnames, addresses, and keys live only in a local, git-ignored `.env`.

```bash
git clone <this-repo>
cd smash-agentic-ai
python -m venv .venv && .venv\Scripts\activate    # Windows
pip install -r requirements.txt
copy .env.example .env     # then edit .env with your own values
python scripts/build_corpora.py      # scrape wiki + index notes locally
streamlit run app/ui.py
```

`.env.example`:

```ini
INFERENCE_BASE_URL=http://<inference-host>:<proxy-port>/v1
INFERENCE_API_KEY=<generated-secret>
AGENT_MODEL=<model-name-and-quant>
JUDGE_MODEL=<model-name-and-quant>
```

The inference machine setup (model server, auth proxy, firewall) is documented in [ARCHITECTURE.md](ARCHITECTURE.md#network-and-security).

## Roadmap

- [ ] **Phase 0:** project skeleton, `.env` config, remote inference smoke test
- [ ] **Phase 1:** one tool, one agent loop, one logged run (vertical slice)
- [ ] **Phase 2:** wiki scraper and SME notes indexed with provenance metadata
- [ ] **Phase 3:** golden dataset v1, DeepEval baseline, judge calibration
- [ ] **Phase 4:** conflict-handling policy, off-topic guardrail, Streamlit reasoning view
- [ ] **Phase 5 (stretch):** structured frame-data tool (SQL), model routing between machines, additional corpora with creator permission

## Results

*Baseline numbers will be added after Phase 3. The goal is to show the improvement over iterations, not only the final score.*

## Attribution

SmashWiki text used under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Every answer that uses wiki content links back to the originating page.
