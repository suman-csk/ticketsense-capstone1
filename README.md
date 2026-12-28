# TicketSense: Capstone 1

**Learner:** Suman Kumar Thakur

TicketSense is a small LLM-based service for Kartly's order desk. For each customer message it labels the intent (one of 12 order-desk intents or `OTHER`), resolves routine tickets (`track_order`, `cancel_order`, `get_refund`, `track_refund`) with a tool-using agent that follows Kartly's written policy, and hands everything else to a human. It is served as a FastAPI app.

## Files

| File | What it is |
|---|---|
| `ReferenceNotebookForTicketsense.ipynb` | The graded notebook, with outputs |
| `main.py` | The FastAPI service (`app = make_app()`) built from the notebook code |
| `requirements.txt` | Dependencies for running the service |
| `.gitignore` | Keeps `.env` and local environments out of Git |

## Run the notebook in Google Colab

1. Open `ReferenceNotebookForTicketsense.ipynb` in Colab (File → Upload notebook, or open it from GitHub).
2. Add your Groq API key as a Colab secret named `GROQ_API_KEY` (key icon in the left sidebar) and allow notebook access.
3. Run all cells from the top (Runtime → Run all).

## Run the notebook in VS Code

1. Create and activate a Python 3.12 virtual environment in the project folder:

   ```bash
   python3.12 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt python-dotenv ipykernel
   ```

2. Create a `.env` file in the project folder with one line, `GROQ_API_KEY=<your key>`. Never commit this file.
3. Open the notebook, select the `.venv` kernel, and run all cells. The first cell calls `load_dotenv()` to load the key from `.env`.

## Run the API locally

With the `.venv` activated and `.env` in place:

```bash
uvicorn main:app --reload
```

Open `http://127.0.0.1:8000/docs` and try:

- `GET /healthz` returns `{"status": "ok"}`.
- `POST /tickets` with a body such as `{"ticket_id": "T-001", "text": "Where is my order <Order ID>?"}` returns a `TicketOut` body and an `X-Request-ID` header.

## Deploy to Render

- Build command: `pip install -r requirements.txt`
- Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
- Environment variable: `GROQ_API_KEY` (set in Render's Environment settings, never in the repository)

## Live URL

https://ticketsense-capstone1-hd9f.onrender.com

Interactive API docs: https://ticketsense-capstone1-hd9f.onrender.com/docs

The service runs on Render's Free instance, which sleeps when idle; the first request after a pause can take 30–60 seconds.
