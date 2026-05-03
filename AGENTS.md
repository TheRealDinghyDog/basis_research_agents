# AGENTS.md

Shared instructions for AI coding agents working on SEEKER. Keep this file lean:
include facts that should be true in every session, and move one-off notes into
the conversation or a task-specific document.

## Project Snapshot

- SEEKER is a Python 3.11 multi-agent deep research pipeline.
- The pipeline maps research territory; it should preserve evidence traceability
  rather than write papers for the user.
- `main.py` orchestrates the Concept Mapper, 10 agents, and 3 human review
  breaks.
- Agents write durable state to SQLite; downstream agents read from the database
  through context builders instead of receiving direct in-memory outputs.
- The argument tree is the main reasoning spine. Every claim should trace to
  evidence where possible.

## Setup And Commands

- Install runtime dependencies: `pip install -r requirements.txt`.
- Install test dependencies when needed: `python3 -m pip install -e '.[dev]'`.
- Optional ConceptNet setup: `gunzip db/conceptnet.db.gz` to create
  `db/conceptnet.db`. Without it, concept mapping falls back to simpler keyword
  expansion.
- Create local env: `cp .env.example .env`, then set only the keys needed for
  the chosen backend and sources. Never commit secrets.
- Run the pipeline:
  `python3 main.py run --problem "Your research question"`.
- Resume a run:
  `python3 main.py run --problem "..." --run-id RUN-YYYYMMDD-XXXX --resume`.
- Select an LLM backend for a run:
  `python3 main.py run --backend anthropic --problem "..."`.
- Check run status: `python3 main.py status --run-id RUN-...`.
- Check keys and active backend: `python3 main.py keys`.
- Run all tests: `python3 -m pytest tests/ -v`.
- Some tests also support standalone execution, for example:
  `python3 tests/test_llm_backends.py`.
- Run focused backend tests: `python3 -m pytest tests/test_llm_backends.py -v`.
- Debug one source handler:
  `python3 main.py test --source openalex --query "neural networks"`.

## Architecture Map

- `main.py` owns CLI parsing, pipeline sequencing, resume checks, and break
  handoff.
- `agents/` contains agent implementations. Each agent exposes
  `run(context, run_id)` and writes its own table rows.
- `core/database.py` owns the SQLite schema and helper functions.
- `core/argument_tree.py` owns `TreeBuilder`, node types, and tree formatting.
- `core/context.py` assembles minimal per-agent context, including argument tree
  slices for downstream agents.
- `core/breaks.py` writes review markdown in `artifacts/`, waits for human
  instructions, and marks break completion.
- `agents/breaks.py` contains agent-side helpers for interpreting break notes;
  do not confuse it with the break flow in `core/breaks.py`.
- `config.json` is the theme/source registry plus LLM defaults. Do not turn it
  into a catch-all feature flag file.
- `concept_map.json` maps natural-language problem concepts to disciplinary
  clusters and themes.

## LLM Backend Rules

- `core/llm.py` supports `anthropic`, `deepseek`, `omlx`, and `ollama`.
- Backend precedence is: `--backend` CLI flag, `LLM_BACKEND`, `config.json`
  `llm.backend`, then auto-detect. The repository default is `null`, which
  means auto-detect: Anthropic if `ANTHROPIC_API_KEY` is set, else Ollama.
- Anthropic, DeepSeek, and oMLX share the Anthropic SDK code path with different
  keys/base URLs. Ollama uses native HTTP.
- DeepSeek must use `DEEPSEEK_API_KEY`; never route or expose
  `ANTHROPIC_API_KEY` to non-Anthropic backends.
- Base URL env overrides beat `config.json`: `ANTHROPIC_BASE_URL`,
  `DEEPSEEK_BASE_URL`, `OMLX_BASE_URL`, `OLLAMA_BASE_URL`, and `OLLAMA_HOST`.
- Cross-backend fallback is opt-in through `LLM_FALLBACK_BACKEND` or
  `config.json` `llm.fallback_backend`. Do not silently add cross-provider
  fallback because it changes cost, privacy, and locality expectations.
- Heavy agents use the backend heavy model and may fall back to the light model.
  Light agents call the light model directly.

## Data And State

- `run_id` is the foreign-key thread through pipeline tables. Do not reuse a
  run ID across different research problems.
- Resume logic is table-presence-based: if an agent wrote any expected rows for
  a run, `--resume` treats that agent as complete. To retry a partial run,
  delete that run's rows from the affected table first.
- There is no migration system. Schema changes require updating
  `core/database.py` and manually handling existing `db/pipeline.db` files.
- Many fields are JSON strings in `TEXT` columns. Use existing JSON helpers and
  accessors rather than ad hoc string parsing.
- Generated run outputs live in `artifacts/`, logs in `logs/`, and runtime
  databases/tokens under `db/`. Do not delete or commit generated local state
  unless the task explicitly asks for it.

## Coding Conventions

- Match the existing Python style. Type hints are welcome but not mandatory.
- Public functions should have useful docstrings.
- Agent prompts are currently Python string literals inside agent files. When
  changing prompts, preserve parseable JSON contracts and fallback parsers.
- Source handlers live primarily in `agents/social.py`: subclass
  `SourceHandler`, set `SOURCE_ID`, implement `search(...)`, register it in
  `SOURCE_HANDLERS`, then wire the source into `config.json`.
- When documentation, `.env.example`, and code disagree, verify against the code
  path being changed and update stale docs in the same patch when practical.
- The `pyproject.toml` console script is still named `aranea`; treat that as a
  legacy name unless the task is explicitly about renaming it.

## Testing Expectations

- Prefer the smallest test command that covers the change, then run the broader
  suite when shared behavior changes.
- Backend routing changes should run
  `python3 -m pytest tests/test_llm_backends.py -v`.
- Argument tree or context changes should run the relevant tree/context tests in
  `tests/` plus any directly affected agent tests.
- Tests often patch `core.argument_tree.DB_PATH` and `core.database.DB_PATH` to
  temporary SQLite files. Reuse that isolation pattern for new tests.

## Agent Workflow

- Start by checking `git status --short --branch` in the worktree you are using.
- Treat other worktrees and untracked generated outputs as user-owned unless the
  user asks you to manage them.
- Keep patches scoped to the task. Avoid unrelated prompt rewrites, data churn,
  artifact rewrites, or broad formatting passes.
- For multi-tool continuity, prefer this file as the shared project instruction
  layer. Claude Code should use a small `CLAUDE.md` wrapper that imports
  `@AGENTS.md` and adds only Claude-specific behavior.
