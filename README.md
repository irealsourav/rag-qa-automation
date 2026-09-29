# RAG QA Automation

An AI assistant for software testers. It reads what a team already has (Jira tickets,
existing tests and past test results) and uses that knowledge to help with testing work:
writing test cases, answering questions about the tests, and explaining why tests fail.

It is a **learning project and a work in progress**. See [Project status](#project-status)
for what works today and what is still planned.

## How it works, in one picture

```
  Jira, test code,           Stored as searchable          Claude (the AI) answers
  test reports         →     "knowledge" (RAG)       →     using that knowledge
                                                                   ↓
                                           test cases, answers, flaky-test fixes
```

**RAG** (Retrieval-Augmented Generation) means: before asking the AI anything, first look
up the most relevant pieces of your own documents, and give those to the AI. The answers
are then based on your project, not just on what the AI generally knows.

## What's in this repository

| Folder | In plain words | Details |
|---|---|---|
| [`rag_engine/`](rag_engine/) | **The AI tool itself** (the RAG engine). Reads each source (Jira, test code, test reports, ...), stores the knowledge, and offers the features below. | [README](rag_engine/README.md) |
| [`demo_app/`](demo_app/) | **A small example website to test**: a blogging app called Conduit. It gives the tool and the tests something real to work on. | [README](demo_app/README.md) |
| [`tests/`](tests/) | **Everything that checks quality**: quick code checks, browser tests of the demo website, and scores for how good the AI's answers are. | [README](tests/README.md) |
| [`sample_data/`](sample_data/) | **Example inputs**: made-up Jira tickets, test files and test reports, so everything can be tried without real company data. | [README](sample_data/README.md) |
| [`docs/`](docs/) | **Design notes**: the plan for where this project is going. | [rag-design.md](docs/rag-design.md) |

Files at the top level are setup files: `requirements*.txt` (Python packages),
`package.json` (JavaScript packages for Cypress), `.env.example` (settings template),
`.github/workflows/` (automatic checks on GitHub).

## What the assistant can do

| Feature | What it does |
|---|---|
| Generate test cases | Writes test cases for a feature, based on the tickets and existing tests |
| Answer questions | "Where are the login tests?", answered from the actual test code |
| Find flaky tests | Spots tests that sometimes pass and sometimes fail, and suggests why |
| Find coverage gaps | Compares requirements with tests to show what is not tested |
| Push tests to Jira | Creates the generated test cases as Jira issues linked to the story |
| Jira tools for AI chat (MCP) | Lets Claude read Jira, create stories and create manual test cases when you ask it in plain words |

## Run everything, step by step

Run these in order from the repo folder. Steps marked **(key)** call Claude and need
`ANTHROPIC_API_KEY` in `.env`; steps marked **(Jira)** need the Jira settings in `.env`.
Everything else runs without any account.

Some steps start a server that keeps running. Open a new terminal tab for those
(**Terminal 2**, **Terminal 3**), and run `source .venv/bin/activate` in each new tab first.

### 1. One-time setup

Needs Python 3.10+ and Node.js 20+.

```bash
git clone https://github.com/irealsourav/rag-qa-automation.git
cd rag-qa-automation

python3 -m venv .venv                     # a private Python just for this project
source .venv/bin/activate                 # use it (run this in every new terminal)
pip install -r requirements.txt -r requirements-dev.txt -r demo_app/backend/requirements.txt

npm ci                                    # Cypress
(cd demo_app/frontend && npm ci)          # the demo website

cp .env.example .env                      # then fill in ANTHROPIC_API_KEY and, optionally, Jira
```

### 2. Unit tests (no account needed)

```bash
pytest tests/unit
```

### 3. Retrieval eval (no account needed)

```bash
python -m rag_engine.sources.jira.index                               # store 18 sample tickets
python -m rag_engine.sources.jira.retriever "how is a failed login handled?"
python -m tests.evals.eval_retrieval --min-hit-at-k 0.9 --min-mrr 0.85
```

### 4. The RAG engine on the sample data

```bash
python -m rag_engine ingest codebase --codebase-path sample_data/cypress_tests
python -m rag_engine ingest test_results --results-path sample_data/test_reports

python -m rag_engine ask "which checkout tests use fixed waits?"                    # (key)
python -m rag_engine generate "applying a discount code at checkout" --count 3      # (key)
TEST_RESULTS_PATH=sample_data/test_reports python -m rag_engine flaky --top-n 3     # (key)
python -m rag_engine coverage --feature-area checkout                               # (key)
```

### 5. The RAG engine's REST API and its Cypress tests

**Terminal 2** (leave it running):

```bash
TEST_RESULTS_PATH=sample_data/test_reports python -m uvicorn rag_engine.api:app --port 8000
```

Back in **Terminal 1**:

```bash
curl http://localhost:8000/health
npm run test:rag-engine                                                             # (key)
```

Stop Terminal 2 with `Ctrl+C` when done.

### 6. The demo website and its browser tests

**Terminal 2**, the demo server (leave it running):

```bash
python -m demo_app.backend.seed
python -m uvicorn demo_app.backend.main:app --port 3000
```

**Terminal 3**, the website (leave it running; open http://localhost:4200 to look at it):

```bash
cd demo_app/frontend && npm start
```

Back in **Terminal 1**:

```bash
npm run test:demo-app
```

If Cypress says `bad option: --no-sandbox` (VS Code terminals), run `unset ELECTRON_RUN_AS_NODE`
and try again. Stop Terminals 2 and 3 with `Ctrl+C` when done.

### 7. Jira

```bash
python -m rag_engine ingest jira                                                    # (Jira)
python -m rag_engine.sources.jira.index --from-jira                                 # (Jira)
python -m rag_engine jira-push QA-1 --count 3 --dry-run                             # (Jira) (key)
python -m rag_engine jira-push QA-1 --count 3                                       # (Jira) (key)
```

Replace `QA-1` with a story from your project. `--dry-run` only shows what would be created.

### 8. MCP: Jira tools inside Claude Code

```bash
claude                                                                              # (Jira)
```

Claude Code finds `.mcp.json`, asks you to approve the `rag-qa-jira` server, and starts it
with `.venv/bin/python`. Type `/mcp` to check it is connected, then ask for example:
*"Create a story in QA for password reset by email, then create manual test cases for it."*

More detail on every command: [rag_engine/README.md](rag_engine/README.md),
[demo_app/README.md](demo_app/README.md), [tests/README.md](tests/README.md).

## Project status

| Part | Status |
|---|---|
| Features above (generate, ask, flaky, coverage, Jira push) | Working |
| MCP server for Jira (read, create story, create test cases) | Working, tested against a fake Jira; not yet tried on a real Jira site |
| Jira retrieval layer + retrieval eval ("Path A" in the design notes) | Working, measured on sample data only |
| Demo app + its browser tests | Working |
| Knowledge from backend API specs and frontend pages | Not built yet |
| Self-healing tests (fixing broken selectors automatically) | Not built yet, planned with LangGraph |
| Scoring the quality of generated tests and fixes | Not built yet |

## Automatic checks on GitHub

| Workflow | When | What it checks |
|---|---|---|
| `CI` | every push and pull request to `main` | Code style, unit tests, the retrieval score, and the demo app (its own tests, its API against the official spec, and the Cypress browser tests). Free: no AI calls |
| `RAG E2E` | only when started by hand | Runs the whole assistant with real AI calls and shows the answers on the run's Summary page. Needs the `ANTHROPIC_API_KEY` secret and costs API credits |

## Tech stack

Python, Claude (Anthropic), ChromaDB, sentence-transformers, LangChain, FastAPI, Typer,
Angular (demo app), Cypress.
