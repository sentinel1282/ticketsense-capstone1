# Ticketsense-capstone1
For FDE Program from IIT Delhi

**Grok Key removed & Deleted from Grok API**

# TicketSense: an LLM order desk for Kartly

Capstone 1 · AI Forward Deployed Engineering (IIT Delhi × Varsity by InterviewBit) · Prashant Khare

Kartly, an online shop in India, gets about 5,000 order-desk messages a day. **TicketSense** is a small LLM service in front of that desk. For every message it:

1. **Labels the intent.** It picks one of Kartly's 12 order-desk intents, or `OTHER` to send the ticket to a person. The model's answer goes through a strict Pydantic contract.
2. **Resolves routine tickets.** Track, cancel, refund and refund status go to a JSON ReAct agent. The agent uses six tools over Kartly's order database, and the business policy is enforced in code.
3. **Verifies every reply before it is sent.** Order ids, ₹ amounts, dates and tracking ids must come from tool results, and the final action must be backed by a tool result that allows it. If a fact can't be verified, a person takes over.
4. **Stays reliable on the Groq free tier.** It uses timeouts, retries only for transient errors, respects `retry-after`, caps parallel calls with a semaphore, and falls back to a safe answer instead of crashing.
5. **Runs as an API.** `POST /tickets` and `GET /healthz` are covered by five tests, and the failure paths use stand-in models.

> **Golden rule:** the service never shares unverified information and never breaks company policy. When it is unsure, the ticket goes to a human.

## Architecture

```mermaid
flowchart LR
    A[POST /tickets] --> B[classify<br/>WINNER prompt · CHOSEN_MODEL]
    B -->|Pydantic TicketLabel| C{agent intent<br/>and confident?}
    C -- no --> H[ESCALATE<br/>HOLDING_REPLY · needs_human]
    C -- yes --> D[run_agent · JSON ReAct<br/>gpt-oss-120b]
    D <-->|commands / observations| T[(6 tools over DB<br/>get_order · track_shipment<br/>get_refund_status · get_policy<br/>cancel_order · handoff_to_human)]
    D --> V{verify}
    V -- problems --> H
    V -- clean --> R[reply to customer]
```

## What is in this repo

```
ticketsense-capstone1/
├── ReferenceNotebookForProject.ipynb   # the graded notebook: Part 0 + all 12 tasks, run end to end
├── README.md
├── main.py                             # the same code as a deployable FastAPI service
├── requirements.txt                    # for deployment
├── .env.example                        # copy to .env locally; .env is never committed
└── .gitignore
```

## How each phase is built

| Phase | What the notebook does | Key design choice |
|---|---|---|
| 1 · Baseline and the bill | Zero-shot Role/Content/Output prompt on 20 SAMPLE tickets; accuracy, tokens and $ per 1,000 tickets | Anything unexpected becomes `OTHER`; the cost is scaled to 1,000 tickets, not reported for 20 |
| 2 · Dataset engineering | Stratified DEV/TEST/POOL splits (30/60/30) from the Bitext dataset with one `random.Random(42)` | Dedup on normalised text, RESERVED texts skipped, sizes and no-overlap enforced with `assert` |
| 3 · Prompts as code | `TicketLabel` contract (`extra="forbid"`); prompts `v1-zero`, `v2-fewshot` and `v3-cot` built from one shared base; winner picked by a rule in code | Few-shot examples come **only from POOL**, and code asserts it; `classify` never raises |
| 4 · Resolution agent | 6 tools over a working copy `DB`; JSON ReAct loop (`max_steps=6`) | Every model mistake becomes an observation; `get_order` must come first, and code enforces it |
| 5 · Verify, then scale | `verify` / `gate` on 32 agent tickets; async `classify_batch` with `Semaphore(3)`, a 30 s timeout and backoff with jitter; SMALL vs LARGE on TEST | Amounts must be real `amount_inr` values, not any digits; the gate escalates through `model_copy` |
| 6 · Ship it | FastAPI `make_app(call=llm)` with a 422 handler and request ids; 5 tests | The model caller is injected, so the failure tests use stand-ins: no tokens, same result every run |

## Results (from my live run)

The notebook's last code cell prints these with ✅ or ❌. Copy your values here after **Runtime › Run all**.

| Success criterion | Target | My run |
|---|---|---|
| Intent accuracy on TEST | ≥ 0.85 | — |
| Agent action accuracy (32 tickets) | ≥ 0.80 | — |
| Unverified facts sent to customers | 0 | — |
| Policy violations | 0 | — |
| Cost per 1,000 tickets (SMALL · LARGE) | both reported | — |
| API tests | 5 / 5 | — |

## Run it

### Google Colab (recommended)
1. Get a free key at [console.groq.com/keys](https://console.groq.com/keys).
2. In Colab, choose **File › Upload notebook** and pick `ReferenceNotebookForProject.ipynb`.
3. Click the key icon, choose **Add new secret**, name it `GROQ_API_KEY`, paste the key and switch on **Notebook access**.
4. Optional: set `SAVE_CACHE_TO_DRIVE = True` in cell 0.4 so cached answers survive a disconnect.
5. Choose **Runtime › Run all**. The first run takes about an hour, mostly waiting on the free tier's limits. Later runs come from the cache and use 0 tokens.

### VS Code / laptop
```bash
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install openai datasets "fastapi[standard]" httpx pydantic python-dotenv ipykernel
cp .env.example .env                                  # then put your key in .env
```
Select the `.venv` kernel. Add `from dotenv import load_dotenv; load_dotenv()` as the first cell, then run all.

### Run the API locally
```bash
uvicorn main:app --reload          # open http://127.0.0.1:8000/docs › POST /tickets › Try it out
```
```json
{"ticket_id": "T-001", "text": "Where is my order KRT-135753?"}
```
`main.py` rebuilds POOL from the dataset at startup, so the few-shot prompt is the same one the notebook used. Set the prompt and model the notebook chose:

| Variable | Value |
|---|---|
| `GROQ_API_KEY` | your key (required) |
| `TICKETSENSE_PROMPT` | your `WINNER` from Task 5 (default `v2-fewshot`) |
| `TICKETSENSE_LABEL_MODEL` | your `CHOSEN_MODEL` from Task 10 (default `openai/gpt-oss-20b`) |

### Deploy on Render (optional, not graded)
Create a **New › Web Service** from this repo.
- **Build:** `pip install -r requirements.txt`
- **Start:** `uvicorn main:app --host 0.0.0.0 --port $PORT`
- **Environment Variables:** add the three variables above.

When the service shows **Live**, open `your-url/healthz`. The free instance sleeps after 15 minutes idle, so the first request can take about a minute.

## Safety rules this project follows
- The Groq key is never in code, outputs or screenshots. It comes from Colab Secrets or an environment variable, and `.env` is git-ignored.
- No TEST row ever appears in a prompt. Few-shot examples come only from POOL, and `assert`s in Task 4 check it.
- The order database is an in-memory mock. Tools change a working copy `DB` and never touch `ORDERS`.
