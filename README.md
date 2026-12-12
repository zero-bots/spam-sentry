# Spam Sentry

**Bot-spam triage for GitHub issues and pull requests, built on the OpenMinion 0.1 Python SDK.**
Cortensor Hackathon #5 entry · **[sentry.zerobots.network](https://sentry.zerobots.network)** · [demo video (1:43)](demo/spam-sentry-demo.mp4) · [submission PR](https://github.com/cortensor/community-projects/pull/170)

Airdrop bait, copy-paste issues from fresh accounts and waves of "Update README.md" pull requests cost maintainers time every week. Spam Sentry reads the newest issues and PRs of a repo, scores each one with signals a person can check, and has an OpenMinion agent write a short note saying what to look at first.

It is **read-only**. It never labels, closes or comments. A maintainer decides.

```
python -m spam_sentry owner/repo --limit 20
```

The output is a Markdown report (`report.md`) with:

- a summary from the agent,
- one row per item with score, label (`likely-spam`, `needs-review`, `ok`) and the reasons,
- the OpenMinion session id, run id, number of model calls, attempt number and run time.

## How it works

```
GitHub REST (read-only) ──► signals.py (deterministic score + reasons)
                                   │
                    @tool triage_repo (READ_ONLY, idempotent)
                                   │
              openminion.Agent (forced_tools=["triage_repo"]) ──► local model (Ollama)
                                   │
                     report.md  (table from the tool, summary from the model)
```

- **The numbers come from code, not from the model.** `signals.py` gives each item points for:
  - crypto/airdrop bait words
  - link shorteners
  - many links with little text
  - account age
  - an author with no public repos
  - several items from one author in the batch
  - text that is ≥60% the same as another author's item
  - one-file PRs with a generic title
  - empty issue bodies
- **The model explains, it does not score.** The tool returns totals, item numbers and reasons, and the report table is built from the tool's own output. If the model misreads a number, the table is still right.
- **Read-only by declaration.** `@tool(min_scope="READ_ONLY", idempotent=True)` lets the OpenMinion action policy run it without a confirmation. A write tool would be confirmed first.

## Setup

Requires Python 3.11+ and [Ollama](https://ollama.com) (free, runs on your machine, no API key).

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
ollama pull qwen2.5:3b
openminion config init --provider ollama
python - <<'PY'
import json; p=".openminion/agents.json"; d=json.load(open(p))
d["providers"]["ollama"].update(model="qwen2.5:3b", timeout_seconds=300)
json.dump(d, open(p, "w"), indent=2)
PY
```

From WSL with Ollama on Windows, also set `base_url` to the Windows host address.

## Run

```bash
# Real model run on the synthetic example (8 made-up items, no network)
python -m spam_sentry example/repo --fixture examples/synthetic.json --limit 8

# Real repo (set GITHUB_TOKEN for a higher rate limit; read access is enough)
python -m spam_sentry openminion/openminion --limit 15

# Signals only, no model
python -m spam_sentry openminion/openminion --no-agent
```

## Tests

```bash
pytest -q
```

- `tests/test_signals.py` covers the scoring and the report.
- `tests/test_agent.py` runs the real `openminion.Agent` with the credential-free `echo` provider. It checks the SDK wiring, the session id and the retry path.
- `tools/reliability.py N` runs N single-attempt agent turns against the local model and counts the outcomes.

## Website

`docs/` is the static site at https://sentry.zerobots.network. `python tools/site_data.py` rebuilds `docs/data/reports.json` from the report files in `runs/`, so the site shows only real output.

## Results

See [BUILDING_BLOCKS_TESTED.md](BUILDING_BLOCKS_TESTED.md) and [WHAT_WE_LEARNED.md](WHAT_WE_LEARNED.md).

`examples/synthetic.json` is made-up data for the demo; its users and links do not exist. On live repos, a high score means "a human should look", never "this person is a bot".

## License

MIT. Made by the ZeroBots developer · contact@zerobots.network
