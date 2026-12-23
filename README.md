# Knock for Law

A Flask application for asking questions about Indian legal documents. It retrieves passages from a local FAISS index and uses an OpenRouter model to generate a response grounded in those passages.

## Local setup

From the repository root, enter the application directory and install the dependencies.

```bash
cd Legal-Consultant-main
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows, activate the environment with `.venv\Scripts\Activate.ps1`.

Set `OPENROUTER_API_KEY` in the application environment or a local `.env` file. Then start the app.

```bash
python app.py
```

Open the local address printed by Flask and enter a question about the included documents.

## Project files

- `data/` contains the legal reference PDFs.
- `vector_db/` contains the FAISS index and corresponding text chunks.
- `utils/` contains document processing, embedding, and retrieval helpers.
- `templates/` and `static/` contain the web interface.

Responses are for educational use. Consult a qualified legal professional for legal advice.
