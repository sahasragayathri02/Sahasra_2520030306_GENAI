# Week 10 GenAI — BERT vs DistilGPT-2 vs Flan-T5

This project packages the supplied `app.py` experiment with a small browser interface.

## Requirements
- Python 3.10–3.12 recommended
- Internet connection for the first model download
- macOS / Windows / Linux

## Run on macOS (including Apple Silicon)

1. Extract the zip file
2. Open Terminal and move into the extracted folder:
   ```bash
   cd path/to/week10_genai
   ```
3. Create a virtual environment:
   ```bash
   python3 -m venv .venv
   ```
4. Activate it:
   ```bash
   source .venv/bin/activate
   ```
5. Upgrade pip and install packages:
   ```bash
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```
6. Start the server:
   ```bash
   uvicorn app:app --reload
   ```
   The first run downloads the three Hugging Face models. Keep the Terminal open.
7. Open the browser:
   - Main interface: http://127.0.0.1:8000
   - API documentation: http://127.0.0.1:8000/docs

## How to perform the experiment

1. Wait until Terminal prints `Models ready.` and Uvicorn reports that it is running.
2. On the web page, keep `[MASK]` in the BERT sentence.
3. Enter a question for DistilGPT-2 and Flan-T5.
4. Optionally enter context, then click **Compare models**.
5. Record each model's output and response time.
6. Click **Run golden test** to test the five built-in DSA questions and compare model scores.
7. For API testing, open `/docs`, expand `POST /compare`, choose **Try it out**, enter JSON, and click **Execute**. You can also run `GET /golden`.

## Example input for `/compare`

```json
{
  "bert_text": "The data structure that uses LIFO order is a [MASK].",
  "text": "Which data structure uses LIFO order?",
  "context": ""
}
```

## Stop the server

Press `Control + C` in the Terminal.

## Troubleshooting

- **`python3` not found:** install Python 3.11 or 3.12, then reopen Terminal.
- **Model download takes time:** the first launch downloads model files; subsequent launches reuse the local cache.
- **Port 8000 is busy:** stop the other server, or run `uvicorn app:app --reload --port 8001` and open `http://127.0.0.1:8001`.
- **Installation errors on Python 3.14:** use Python 3.11 or 3.12 for best compatibility with the ML packages.
- **Server starts but browser fails:** confirm the Terminal says the server is running and that you opened `http://127.0.0.1:8000`.

## What the experiment demonstrates

- BERT: masked-word prediction (`fill-mask`).
- DistilGPT-2: autoregressive text generation.
- Flan-T5: text-to-text generation / instruction following.
- FastAPI: exposes `/compare` and `/golden` endpoints.
- Timing: records approximate inference time in milliseconds.
