# Repository Guidelines

## Project Structure & Module Organization
This repository is a small Python RAG demo with a flat layout. Main application entry points live in the root:

- `app_file_uploader.py` uploads `.txt` knowledge files into the vector store.
- `app_qa.py` runs the Streamlit chat UI.
- `rag.py` builds the retrieval + prompt + model chain.
- `knowledge_base.py`, `vector_stores.py`, `file_history_store.py`, and `config_data.py` hold ingestion, storage, history, and shared settings.

Runtime data is stored in `data/`, `chat_history/`, `chroma_db/`, `md5.text`, and `__pycache__/`. Treat these as generated artifacts; do not hand-edit persisted vector data.

## Build, Test, and Development Commands
Use a virtual environment before running commands.

- `streamlit run app_file_uploader.py` — start the knowledge-base upload page.
- `streamlit run app_qa.py` — start the chat QA interface.
- `python rag.py` — run a quick CLI smoke test of the RAG chain.
- `python -m compileall .` — verify Python files parse successfully.

If dependencies are missing, install the packages used by the imports in this repo, such as `streamlit`, `langchain`, `langchain-chroma`, `langchain-community`, and `langchain-text-splitters`.

## Coding Style & Naming Conventions
Follow PEP 8 with 4-space indentation. Use:

- `snake_case` for functions, variables, and module filenames.
- `PascalCase` for classes such as `RagService` and `KnowledgeBaseService`.
- Short, focused modules; keep Streamlit UI code in app entry files and business logic in service modules.

Prefer explicit configuration in `config_data.py` over hard-coded values scattered across files.

## Testing Guidelines
There is no automated test suite yet. For changes, run the relevant Streamlit app and a lightweight smoke check with `python rag.py` or `python -m compileall .`.

If you add tests, place them under `tests/` and use `pytest` with names like `tests/test_rag.py`. Prioritize ingestion, retrieval, and history persistence paths.

## Commit & Pull Request Guidelines
This repository currently has no commit history, so use clear imperative commit messages, for example:

- `feat: add metadata to uploaded documents`
- `fix: handle empty retrieval results`

Pull requests should include a short summary, affected files, manual verification steps, and screenshots for Streamlit UI changes.

## Security & Configuration Tips
Keep API credentials out of the repository. Set provider secrets such as `DASHSCOPE_API_KEY` through environment variables. Avoid committing local data from `chat_history/`, `chroma_db/`, or personal sample documents unless intentionally updating fixtures.
