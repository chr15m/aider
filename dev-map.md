# Aider Developer Map

## 1. System Architecture Overview

```
                      ┌───────────────────────────┐
                      │    aider/main.py (CLI)    │
                      └─────────────┬─────────────┘
                                    │ initializes
     ┌──────────────┬───────────────┼───────────────┬──────────────┐
     ▼              ▼               ▼               ▼              ▼
┌──────────┐  ┌───────────┐   ┌───────────┐   ┌───────────┐  ┌───────────┐
│ aider/   │  │  aider/   │   │  aider/   │   │  aider/   │  │  aider/   │
│  io.py   │  │ models.py │   │  repo.py  │   │history.py │  │coders/    │
│(Terminal)│  │(LLM Meta) │   │(Git Ops)  │   │(Summarize)│  │*_prompts  │
└────┬─────┘  └─────┬─────┘   └─────┬─────┘   └─────┬─────┘  └─────┬─────┘
     │              │               │               │              │
     └──────────────┴───────┬───────┴───────────────┴──────────────┘
                            ▼
              ┌───────────────────────────┐
              │ aider/coders/base_coder.py│
              │   (Central Orchestrator)  │
              └─────────────┬─────────────┘
                            │ dispatches
           ┌────────────────┴────────────────┐
           ▼                                 ▼
┌──────────────────────┐          ┌──────────────────────┐
│  aider/commands.py   │          │ aider/coders/*.py    │
│  (Slash Commands)    │          │ (Format Engines:     │
│                      │          │  diff, whole, udiff) │
└──────────────────────┘          └──────────────────────┘
```

---

## 2. Core Modules & Responsibilities

| File | Primary Responsibility | Key Functions / Classes / Symbols |
| :--- | :--- | :--- |
| **`aider/main.py`** | CLI entry, config loading, coder lifecycle, top-level REPL loop. | `main()`, `setup_git()`, `check_gitignore()`, `register_models()`, `SwitchCoder` loop. |
| **`aider/args.py`** | Argument parsing (`configargparse`), config hierarchy (`.aider.conf.yml`, `.env`). | `get_parser()`, `resolve_aiderignore_path()`. |
| **`aider/coders/base_coder.py`** | Central engine: prompt assembly, LLM dispatch, file edits, auto-commits, background worker hooks. | `Coder.create()`, `Coder.run()`, `send_message()`, `format_chat_chunks()`, `apply_updates()`, `auto_commit()`. |
| **`aider/coders/base_prompts.py`** | Base prompt strings and templates inherited by coder format prompt classes. | `CoderPrompts`: `files_content_prefix`, `read_only_files_prefix`, `lazy_prompt`, `overeager_prompt`, `shell_cmd_prompt`. |
| **`aider/commands.py`** | Slash command handling (`/add`, `/drop`, `/commit`, `/undo`, `/save`, `/read-only`, etc.). | `Commands.run()`, `cmd_add()`, `cmd_drop()`, `cmd_commit()`, `cmd_undo()`, `cmd_read_only()`, `_generic_chat_command()`. |
| **`aider/repo.py`** | Git encapsulation: commits, staging, tracked file discovery, diff generation, dirty tracking. | `GitRepo.commit()`, `GitRepo.get_tracked_files()`, `GitRepo.diff_commits()`, `GitRepo.ignored_file()`, `GitRepo.path_in_repo()`. |
| **`aider/models.py`** | Model metadata, context windows, cost calculations, parameter adapters (`thinking_tokens`, `reasoning_effort`). | `Model`, `ModelSettings`, `model_info_manager`, `MODEL_SETTINGS`, `MODEL_ALIASES`. |
| **`aider/history.py`** | Token-budgeted chat history compression, recursive split-and-summarize logic. | `ChatSummary.too_big()`, `ChatSummary.summarize()`, `ChatSummary.summarize_all()`. |
| **`aider/io.py`** | Terminal interaction (`prompt-toolkit`), history management, styling, confirmations. | `InputOutput.get_input()`, `InputOutput.confirm_ask()`, `AutoCompleter`, `tool_output()`, `tool_error()`. |

---

## 3. Critical Control Flows

### A. Lifecycle & Startup (`aider/main.py`)
1. Parses CLI flags (`aider/args.py`) and merges with `.aider.conf.yml` & `.env`.
2. Inspects or initializes Git root (`setup_git()`, `GitRepo`).
3. Instantiates `Model` for main, editor, and weak models (`aider/models.py`).
4. Instantiates `InputOutput` (`aider/io.py`) and `Commands` (`aider/commands.py`).
5. Calls `Coder.create(...)` which selects the coder subclass based on `edit_format`.
6. Enters REPL loop (`while True: coder.run()`), catching `SwitchCoder` exceptions to dynamically hot-swap models or modes without restarting.

### B. User Input & Command Routing (`base_coder.py` -> `commands.py`)
1. `coder.get_input()` prompts via `io.get_input()`.
2. `preproc_user_input()`:
   - If input starts with `/` or `!`, delegates to `commands.run(inp)`.
   - Methods named `cmd_<name>` in `Commands` handle corresponding commands.
   - Any command can raise `SwitchCoder(...)` to re-initialize the coder instance with new settings.
   - If plain prompt: scans for file mentions (`check_for_file_mentions()`) and URLs (`check_for_urls()`).

### C. Prompt Assembly & History Management (`base_coder.py` -> `history.py`)
1. `format_chat_chunks()` builds:
   - System prompt via `fmt_system_prompt()` (injecting platform info, language, laziness reminders from `base_prompts.py`).
   - Repo map (`get_repo_messages()` via `repomap.py`).
   - Read-only files (`get_readonly_files_messages()`).
   - Editable chat files (`get_chat_files_messages()`).
   - Historical conversation (`done_messages`).
   - Current turn messages (`cur_messages`).
2. When `done_messages` exceeds `max_chat_history_tokens`:
   - `base_coder.py` invokes `summarize_start()` in a background worker thread.
   - `history.py:ChatSummary` splits history into head/tail and uses the weak model to summarize the head into a compact briefing.

### D. LLM Interaction & Response Processing (`base_coder.py` -> `models.py`)
1. `send_message()` checks token budget via `check_tokens()`.
2. Dispatches request via `model.send_completion()` through LiteLLM.
3. Streams or renders incremental output (`mdstream`), extracting reasoning tags (`<think>`) and shell command recommendations.
4. Accounts for prompt, completion, and cache tokens (`calculate_and_show_tokens_and_cost()`).

### E. Applying Edits & Git Commits (`base_coder.py` -> `repo.py`)
1. `apply_updates()`:
   - Extracts diff blocks or full file contents according to the coder subclass (`get_edits()`).
   - Validates file write permissions (`allowed_to_edit()`).
   - Applies modifications to disk.
2. `auto_commit()` (if `self.auto_commits` enabled):
   - Invokes `repo.commit(fnames=edited, context=...)`.
   - Generates commit messages using the weak model (`repo.get_commit_message()`).
3. If `auto_lint` or `auto_test` are active, runs linters/tests and reflects errors back to the LLM on failure.

---

## 4. Key Extension Points

| If you want to... | Look here |
| :--- | :--- |
| **Add or change a `/slash` command** | `aider/commands.py` (add `cmd_<name>(self, args)`). |
| **Change how files are added, dropped, or read** | `aider/commands.py`: `cmd_add()`, `cmd_drop()`, `cmd_read_only()`. |
| **Change CLI flags or config options** | `aider/args.py`: `get_parser()`, then handle in `aider/main.py`. |
| **Change system prompt instructions or reminders** | `aider/coders/base_prompts.py` (text templates) & `base_coder.py`: `fmt_system_prompt()`. |
| **Modify Git commits, attribution, or diffs** | `aider/repo.py`: `GitRepo.commit()`, `GitRepo.get_diffs()`. |
| **Add support for new LLM capabilities/flags** | `aider/models.py`: `ModelSettings`, `configure_model_settings()`. |
| **Change terminal input, autocomplete, or formatting** | `aider/io.py`: `InputOutput.get_input()`, `AutoCompleter`. |
| **Change history summarization limits or prompts** | `aider/history.py`: `ChatSummary.summarize_real()`, `prompts.summarize`. |
