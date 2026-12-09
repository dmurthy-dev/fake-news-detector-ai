# Fake News Detector AI

A Python and Streamlit prototype for checking news and article credibility from pasted text, URLs, PDFs, or images. It runs local scoring rules and optionally calls an LLM (via OpenRouter) when an API key is configured.

---

## How It Works
- `app.py` -- Streamlit web interface for pasting text, entering URLs, or uploading PDFs/images.
- `ingest.py` -- Extracts text from web pages (`BeautifulSoup`), PDFs (`pdfplumber`), and images (`pytesseract`), and checks language (`langdetect`).
- `analyzer.py` -- Splits sentences (NLTK with regex fallback), builds an extractive summary, and calculates a 0-100 heuristic score.
- `backend.py` -- Sends claims to OpenRouter (`meta-llama/llama-3-8b-instruct`) when `OPENROUTER_API_KEY` is provided, and falls back to offline mode when no key is set.
- `config.py` -- Reads `OPENROUTER_API_KEY` from environment variables or Streamlit secrets (never hardcoded in Git; see `SECURITY_NOTES.md`).
- `utils.py` -- Caching, hashing, and safe JSON parsing helpers for model outputs.

---

## Run Locally & Live App
1. Install packages: `pip install -r requirements.txt` (see `README_RUN.md` if NLTK or Windows packages need setup help).
2. *(Optional)* Add `OPENROUTER_API_KEY` to your environment or a local git-ignored `.streamlit/secrets.toml` file under `[api_keys]`. Without a key, the app runs in offline mode using local rules.
3. Start the app: `streamlit run app.py`
4. **Live App:** https://fake-news-detector-gdfx873foxlsjyj97ntbbf.streamlit.app/

---

> AI tools help me with writing clarity, structuring notes, and clarifying setup steps; testing, secret checks, and commits are my own.
