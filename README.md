# Grounded RAG FAQ Chatbot

A source-grounded Retrieval-Augmented Generation (RAG) chatbot built with **Streamlit**, **Sentence Transformers**, **FAISS** cosine-similarity search, and **Groq**. The language model receives **only** the user's question and retrieved dataset records—preventing hallucination. When no record clears the similarity threshold, the app returns exactly:

> I could not find this information in the provided dataset.

The bundled Northstar College FAQ CSV is a small fictional teaching dataset; users can upload any custom CSV or JSON knowledge base (up to 25 MB) directly from the sidebar.

## Screenshots

| Chatbot Home | Library Query (Grounded) | Tuition Query (Grounded) |
|---|---|---|
| ![Chatbot home](screenshots/chatbot-home.png) | ![Library answer](screenshots/library-answer.png) | ![Tuition answer](screenshots/tuition-answer.png) |

## Key Features

- **Strict source grounding:** Prompts constrain Groq to JSON-structured answers derived solely from retrieved records, with source citations.
- **Refusal guard:** Queries below the similarity threshold trigger a fixed refusal response without calling the LLM.
- **Custom datasets:** Upload .csv or .json files (list of records or object with ecords/data); empty and duplicate rows are cleaned automatically.
- **Fast local retrieval:** Uses sentence-transformers/all-MiniLM-L6-v2 embeddings with an in-memory FAISS IndexFlatIP cosine-similarity index.
- **Offline tests & evaluation:** Automated pytest suite and evaluate.py smoke benchmark run without live API credentials.

## Quick Start

**Requirements:** Python 3.10+, a [Groq API key](https://console.groq.com/), and internet access on first run to download the embedding model.

`powershell
git clone https://github.com/kl2300032426/grounded-rag-faq-chatbot.git
cd grounded-rag-faq-chatbot
python -m venv .venv
.\.venv\Scripts\Activate.ps1    # macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
Copy-Item .env.example .env     # macOS/Linux: cp .env.example .env
`

Set your key in .env:

`	ext
GROQ_API_KEY=your_key_here
GROQ_MODEL=openai/gpt-oss-120b
`

Run the app bound to loopback:

`powershell
streamlit run app.py --server.address 127.0.0.1
`

## How It Works

1. Load and clean the selected CSV/JSON dataset with pandas.
2. Convert each row into a searchable text record with a unique source ID.
3. Generate normalized sentence embeddings and index them in FAISS IndexFlatIP.
4. Retrieve up to 	op-k records exceeding the similarity threshold.
5. If no records match, return the fixed refusal message without invoking the LLM.
6. Otherwise, pass only the retrieved records and question to Groq with a JSON-constrained grounding prompt.
7. Display a concise, grounded answer while keeping raw retrieved rows internal.

> **Note:** Similarity thresholding is an initial relevance guard rather than a formal proof of entailment. Review retrieval quality and dataset curation before using in consequential workflows.

## Tests & Evaluation

Run unit tests (uses a deterministic embedding double; no API key required):

`powershell
python -m pytest -q
`

Run the real embedding/FAISS smoke evaluation on the bundled CSV:

`powershell
python evaluate.py
`

See [TEST_REPORT.md](TEST_REPORT.md) for 10 reproducible test cases, expected vs. offline evaluation outputs, and groundedness notes.

## Security & Deployment Notes

- API keys stay server-side in .env and are never exposed to the browser.
- Uploaded files are capped at 25 MB.
- Local runs bind to 127.0.0.1; public deployments should configure authentication, network controls, and platform secret storage.