# AI E-Commerce Assistant

A Streamlit prototype that routes shopping questions to the right source: policy FAQs, a local product catalog, or small talk.

| Route | What it does | Try asking |
|---|---|---|
| FAQ | Retrieves related FAQ entries from ChromaDB and uses them as context for the reply. | “How do I return an item?” |
| Catalog | Generates a SQLite query over a local product snapshot and summarizes matching rows. | “Show me Nike shoes under ₹3,000.” |
| Small talk | Handles basic conversational questions. | “What can you do?” |

![Screenshot of the shopping assistant](app/resources/product-ss.png)

## Run locally

From the repository root, install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Create a local `.env` file in the repository root:

```dotenv
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=your_supported_groq_model_id
```

The FAQ route currently selects its model separately in `app/faq.py`. The first run may download the local embedding model. Never commit your `.env` file.

```bash
python -m streamlit run main.py
```

## Architecture

Streamlit → semantic router → FAQ retrieval (ChromaDB), Text-to-SQL (SQLite), or small talk → response.

![Architecture of the shopping assistant](app/resources/architecture-diagram.png)

## Evaluation and limits

This is a local proof of concept. Catalog prices come from a snapshot, not a live retailer feed. There is no published accuracy or latency benchmark yet. Before a public deployment, restrict catalog queries to read-only access and validate them outside the model.

For an initial evaluation, use labeled FAQ, catalog, small-talk, and unsupported requests. Record route match, whether each answer is supported by the relevant FAQ or catalog row, and whether the assistant abstains when evidence is missing.
