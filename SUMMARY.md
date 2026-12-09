# Summary

Project: Fake News Detector AI

## Purpose
Evaluate article credibility from text, URLs, PDFs, or images using transparent local scoring rules and optional AI fact-checking.

## Key Stabilization Notes
- Added a regex fallback sentence splitter so missing NLTK `punkt_tab` data does not crash startup.
- Guarded `session_state` handling and JSON parsing so malformed AI replies do not break the UI.
- Switched API key loading (`config.py`) to read only from environment variables or Streamlit secrets, falling back cleanly to offline mode when no key is set.
- See `SECURITY_NOTES.md` and `README_RUN.md` for setup and secret-handling notes.
