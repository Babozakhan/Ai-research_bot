# Pro Research AI — Academic Research Bot

Academic research assistant that synthesises Wikipedia content with user-uploaded documents (PDF, DOCX, TXT) into a structured, multi-page PDF manuscript with cover page, table of contents and auto-generated bibliography.

**▶ Try it:** https://nexoraailabs.netlify.app/demos/ai-research-bot/

Built by [Shahab Ullah Khattak](https://github.com/shahabk10) · [Nexora AI](https://nexoraailabs.netlify.app/)

## Features

- Multi-source synthesis: Wikipedia + uploaded PDF/DOCX/TXT
- Formatted PDF output: cover page, TOC, numbered sections
- Selectable academic tone: Basic / Professional / Deep Research
- Automatic citations and bibliography
- Glassmorphism Streamlit UI

## Tech stack

- Python 3.10+
- Streamlit (web UI)
- See `requirements.txt` for the full dependency list

## Run locally

```bash
git clone https://github.com/shahabk10/Ai-research_bot.git
cd Ai-research_bot
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

## Project structure

```
Ai-research_bot/
├── app.py
├── requirements.txt
├── src/
│   └── __init__.py
├── tests/
│   └── test_smoke.py
├── .gitignore
└── README.md
```

## Tests

```bash
pip install pytest
pytest -q
```



## Author

Shahab Ullah Khattak — AI Engineer, Islamabad, Pakistan · [GitHub](https://github.com/shahabk10) · [Nexora AI](https://nexoraailabs.netlify.app/)
