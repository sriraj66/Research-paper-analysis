# Research Helper

A Streamlit chat app for asking questions about research papers. Upload PDFs and it answers from their content.

## Features
- Upload one or more PDFs (up to 100 pages each)
- Chat with streamed answers

## Tech stack
Python, Streamlit, Embedchain, OpenAI (gpt-4o-mini), Chroma

## Run locally
```bash
git clone https://github.com/sriraj66/Research-paper-analysis.git
cd Research-paper-analysis
pip install -r requirements.txt
echo "OPEN_API_KEY=your-openai-key" > .env
streamlit run app.py
```
The variable is named `OPEN_API_KEY`.

With Docker: `docker compose up -d --build`, then open http://localhost:8080.
