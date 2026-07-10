# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

CarthagoLex is a French legal-assistant web app specialized in droit des étrangers (immigration law), droit administratif, and droit de la sécurité sociale. It's a RAG (Retrieval-Augmented Generation) pipeline: a Flask backend retrieves relevant legal documents from a FAISS vector index and feeds them, together with a strict system prompt, to an OpenAI model to produce sourced legal analysis. The app targets a professional user (a jurist at cabinet Pro'action Conseil), not the end client — responses are meant to be reviewed by a human before use.

All application code, prompts, and UI copy are in French.

## Commands

```bash
# Setup
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # then fill in OPENAI_API_KEY

# Run the app (serves both the API and index.html)
python app.py                          # http://localhost:5000

# Build the FAISS index from a folder of source documents (.txt/.pdf/.md)
python scripts/index_documents.py --docs_dir data/docs --index_dir data/faiss_index
```

There is no linter, formatter, or CI configured. There is currently **no test suite** in the repo (`tests/` does not exist) even though the README references `python -m pytest tests/` — don't assume that command works.

## Architecture

### Request flow (chat)

`index.html` (static, vanilla JS, no build step) → `POST /api/chat` in `app.py` → `chains/rag_chain.run_chain()` → `chains/rag_pipeline.CarthagoLexPipeline.run()`:

1. `models/retriever.LegalRetriever.retrieve()` embeds the query (`models/embedder.embed_text`, OpenAI `text-embedding-3-small`) and searches the FAISS index at `config.FAISS_INDEX_PATH`.
2. `utils/validators.py` gates the response: `has_sufficient_sources` (min doc count) and `has_reliable_scores` (score ≥ `SCORE_THRESHOLD = 0.45`). If either fails, the pipeline short-circuits and returns `config.LOW_CONFIDENCE_MESSAGE` instead of calling the LLM — never let the LLM answer on weak/no retrieval.
3. `utils/citation_formatter.py` builds the `context` block (for the prompt) and the `sources_text` (for display) from retrieved docs.
4. The final prompt concatenates: the system prompt loaded from `config.SYSTEM_PROMPT_PATH` (`prompts/system_prompt.txt`) + the mode-specific instruction block (hardcoded per-mode in `CarthagoLexPipeline._mode_instruction`) + the user query + the retrieved context + a fixed "never invent a source" constraints block.
5. The LLM callable is injected into the pipeline, not imported inside it — `chains/rag_chain._build_llm_callable()` wraps the OpenAI chat completion call and is passed into `CarthagoLexPipeline(llm_callable=...)`. Follow this injection pattern if you add a new LLM backend rather than importing OpenAI directly inside the pipeline.

Document generation (`POST /api/generate-document`) is a **separate, simpler path**: `chains/doc_chain.generate_doc()` picks a template string from `DOC_TEMPLATES` (contrat/recours/courrier/conclusion) and calls OpenAI directly — it does not go through the retriever/pipeline at all.

### Graceful degradation is a deliberate, pervasive convention

Every layer is written to degrade rather than crash when a dependency is missing, and every endpoint in `app.py` follows the same try/except pattern: attempt the real pipeline, `except ImportError` return a `"status": "fallback"` response, `except Exception` return a 500. Preserve this pattern when adding endpoints or modifying existing ones:
- `LegalRetriever._load_index()`: if `faiss` isn't installed or `index.faiss`/`documents.pkl` don't exist under `FAISS_INDEX_PATH`, it logs and falls back to `_fallback_docs()` (a synthetic "no source found" doc) instead of raising.
- `doc_chain.generate_doc()`: if `openai` import fails, falls back to `_fallback_doc()`, a static template response.
- `models/generator.py` (`build_llm`/`fake_llm`) is a canned-response fallback LLM, structured to match the `analyse_risque` mode's section headings. Note: nothing currently imports `models/generator.py` — `chains/rag_chain.py` builds its own OpenAI callable directly. Treat `models/generator.py` as an available-but-unwired fallback, not dead code to delete without checking intent.

### Config

`config.py` is the single place reading environment variables (via `python-dotenv`, loaded from `.env`). Don't read `os.getenv` elsewhere for values already defined here — import from `config` instead (see every module under `chains/`, `models/`, `scripts/`). `.env.example` documents every variable; keep it in sync if you add a new one.

### The four analysis modes are defined in three places — keep them in sync

`analyse_risque`, `controle_qualite`, `interpretation_texte`, `redaction_recours` each have their own required output structure (section headings), duplicated across:
- `chains/rag_pipeline.CarthagoLexPipeline._mode_instruction()` (used to build the live prompt)
- `prompts/system_prompt.txt` (the base system prompt, loaded at runtime and also lists the same per-mode structures)
- `app.py`'s `GET /api/modes` (id/label pairs the frontend uses to render mode buttons)
- `index.html`'s hardcoded mode buttons (`setMode('analyse_risque')`, etc.)

If you add, rename, or restructure a mode, update all four.

### Two system prompts exist — only one is wired in

`prompts/system_prompt.txt` is the one actually loaded by `CarthagoLexPipeline._load_system_prompt()` at runtime. `prompts/system_prompt_carthagolex.md` is a much more detailed persona/methodology spec (4-step risk analysis method, doctrinal/temporal verification steps, VALIDÉ/À VÉRIFIER/ERREUR QA report format) that is **not read by any code** — it reads as the source-of-truth design doc that `system_prompt.txt` is a condensed runtime version of. If asked to change CarthagoLex's behavior/persona, check whether the `.md` should be updated too for consistency, but know that only the `.txt` affects actual output.

### Frontend

`index.html` is a single self-contained static file (inline `<style>` and, further down, inline `<script>`) — no bundler, no framework, no `npm` build step for the Flask app. `app.py` serves it directly via `send_from_directory(".", "index.html")` at `/`. Edit it in place.

### Orphaned Node.js scaffold — ignore unless asked to revive it

`package.json` and `server.js` are a disconnected, unused Express stub (`server.js` just serves a "Welcome" string on port 3000) — they are not part of the CarthagoLex Flask app and nothing in `app.py`/`chains`/`models` depends on them. Note also that **`package.json` is malformed**: its contents are a literal string with escaped `\n`/`\"` sequences rather than actual newlines/quotes, so it is not valid JSON and `npm install` will fail against it as-is. Don't assume the Node side works; treat the Python/Flask stack as the real application.

### Data directory

`data/faiss_index` (index.faiss + documents.pkl) and `data/docs` (source documents for indexing) are runtime/generated paths, not present in the repo — they must be created via `scripts/index_documents.py` before retrieval will return real (non-fallback) results.
