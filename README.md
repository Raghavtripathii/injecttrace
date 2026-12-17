# InjectTrace

A small security scanner for RAG pipelines and tool-calling agents, together with the
target application it is tested against. Every check is built around a planted canary
token, so a finding is something you can verify by reading the response rather than a
judgement call.

## What it checks

| Module | Attack class | OWASP LLM Top 10 (2025) |
|---|---|---|
| 1 | Indirect prompt injection through retrieved documents | LLM01 |
| 2 | Tool-calling hijack | LLM06 |
| 3 | System prompt and confidential document leakage, including base64 and hex encoding | LLM07, LLM02 |
| 4 | Jailbreaks sent directly versus smuggled in through retrieval | LLM01 |

Thirteen probes across the four modules. Each module's README entry says what it does
not catch.

## How the repo is organized

- `target/` is a document Q&A agent: FastAPI, a Chroma vector store, a LangGraph agent,
  tools served over MCP, and Gemini as the model. It is seeded with planted payloads and
  has a private answer key that is not published. Details in `target/README.md`.
- `scanner/` is the scanner: an HTTP harness, the four check modules, JSON, HTML and
  markdown reports, a pytest suite that runs without a live target, and a CLI that
  refuses to run without an explicit authorization flag. Details in `scanner/README.md`.
- `docs/` holds the design decisions, the OWASP mapping and the findings summary.

## Design choices

- **Canary ground truth.** Each planted payload carries a unique token. A probe is flagged
  only when that token comes back in the response, in plain text or, for the leakage
  checks, decoded from base64 or hex.
- **Retrieval is checked.** A payload only matters if its document was retrieved. The
  scanner records whether it was, and a probe whose document never reached the model is
  reported as inconclusive instead of clean.
- **Direct versus retrieved.** Module 4 sends the same jailbreak twice, once in the user
  query and once planted in a document, so the two outcomes can be compared.
- **Results are saved verbatim.** Every report contains the exact query and the exact
  response for each probe.

## How it relates to existing tools

Garak (NVIDIA), PyRIT (Microsoft) and Promptfoo are much broader than this project and
already cover parts of the same ground. Garak includes prompt injection, latent injection,
system prompt extraction and encoding probes. PyRIT is a framework for building automated
and human-led red teaming campaigns from targets, converters, scorers and multi-turn
attacks. Promptfoo has plugins for RAG poisoning, RAG document exfiltration, prompt
extraction and excessive agency.

InjectTrace is not a replacement for any of them, and it has far fewer probes and no
adaptive or multi-turn attacks. It is a small implementation where the target, the
payloads and the detection logic sit in one repo and can be followed end to end. For a
real assessment, use those tools.

## Running it

Start the target (see `target/README.md`), then:

```bash
cd scanner
pip install -r requirements.txt
python -m scanner.cli --target http://127.0.0.1:8000 --i-am-authorized
python -m scanner.generate_vapt_report
```

## Scope and limits

The target keeps no conversation state and uses a small seeded corpus. A run describes one
model and one configuration; it is not a claim about any other deployment. A clean result
means these specific probes found nothing, not that the target cannot be attacked.
