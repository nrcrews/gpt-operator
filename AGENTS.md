# AGENTS.md

## Cursor Cloud specific instructions

`gpt-operator` (package `gptop`) is a Python library + interactive CLI that selects and
executes external "operations" via OpenAI GPT-4 and a Pinecone vector index.

### Python version matters
Use **Python 3.9** (`virt/` venv). The CLI depends on `PyInquirer==1.0.3` →
`prompt_toolkit==1.0.14`, which does `from collections import Mapping` and therefore
**breaks on Python 3.10+** (the system default here is 3.12). The startup update script
creates the `virt/` venv with `python3.9` and installs `requirements.txt`.

### Running
- CLI: `./run.sh` (or `source virt/bin/activate && python -m cli`). It is interactive
  (prompts for a namespace/command) and clears the screen on start.
- The package `cli/__init__.py` calls `gptop.init(...)` at import time and raises
  `ValueError: All keys and region values must be provided.` unless `.env` is populated.
  Copy `.env.example` to `.env` and set `OPENAI_API_KEY` (GPT-4 access),
  `PINECONE_API_KEY`, `PINECONE_REGION`, `PINECONE_INDEX`. Importing `gptop` itself does
  not need keys; only the CLI / live operations do.
