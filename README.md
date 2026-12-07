# ple-harness: make it write

A harness for [Physical Engineering's Last Exam](https://www.kaggle.com/competitions/physical-engineerings-last-exam).
It started from the kit's `custom-openai` sample (Apache-2.0): OpenAI-compatible streaming, MCP discovery, context
compaction and deadline-aware retries. It runs unchanged on any `google-cloud/*` model.

On open models, the dominant failure in our dev runs was not wrong engineering. The run ended without the required
files: the model was still reading drawings, PDFs and schedules when its budget ran out. Each layer added here
answers one failure we measured.

| Layer | What it does | Setting |
|---|---|---|
| Environment probe | Before the first script, lists the Python modules present and missing in the task container, so scripts do not die on `ModuleNotFoundError` | always on |
| Step budget and write phase | Caps model calls. At `STEP_WRITE_AT` × budget the model is told to write every deliverable now, and each later tool result shows the calls left | `STEP_BUDGET` (0 = off), `STEP_WRITE_AT` (0.6) |
| Finish gate | A final answer goes back to the model while any deliverable named in the instruction, or claimed in the answer, is missing or empty | `FINISH_GATE` (3) |
| Early-finish review | One audit pass when the model finishes with less than this share of its time used | `REVIEW_EARLY` (0.25) |
| Grace and fallback writer | At the budget with files missing: a short grace window, then one no-tools call (low reasoning effort) writes a script that produces every missing file; the harness runs it in the task container and checks again | automatic |
| Prompt add-ons | `verify` (check every hard constraint with code before finishing), `checklist` (a deliverables checklist kept up to date), `register` (fill the requirement register as you go) | `PROMPT_ADDONS=verify,checklist,register` |

Unchanged from the sample: the tools (`bash`, `read_file`, `write_file`, `edit_file`), direct MCP tools or
`mcp_find`/`mcp_call` for large catalogs, head/tail truncation of large outputs, compaction at `COMPACT_AT_TOKENS`,
retries with backoff, and the final summary three minutes before the deadline.

Model-specific handling lives in the protocol layer only. Gemma's leaked `<thought>` blocks are stripped from the
final message, and `max_completion_tokens` falls back to `max_tokens` when an endpoint rejects it.

## Files
| File | Purpose |
|---|---|
| `serve.py` | Entry point: the taskbridge WebSocket server; hands each task to `harness.solve` |
| `harness.py` | Agent loop, tools, the layers above, deadline management |
| `taskbridge.py` | Serve protocol (from the kit) |
| `submission.yaml` | Model declaration, install and serve commands, settings |
| `artifacts/` | Dev-set outputs from `eval/run.py` |

## Run locally
```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
MODEL_BASE_URL=... MODEL_API_KEY=... MODEL_NAME=... PORT=8765 .venv/bin/python serve.py
# from the competition repository:
uv run python eval/run.py --url ws://127.0.0.1:8765 --name ple-harness --tasks <task>
```

## License
Apache-2.0 (see LICENSE). Based on the `custom-openai` sample harness from google-research/ple.
