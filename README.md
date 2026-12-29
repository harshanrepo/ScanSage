# ScanSage

Ask questions about scanned documents and get answers with the page number they came from.

ScanSage is a small OCR + RAG project that I'm building to learn how both work. It is designed to run on a laptop with free tools and no GPU.

> **Status:** work in progress. I'm on Phase 1, so the full app doesn't work yet.

## How it will work

```
Adding a document:
Scan/PDF -> OCR -> clean text -> chunks -> embeddings -> vector DB

Asking a question:
Question -> embedding -> find similar chunks -> LLM -> answer + page number
```

## Planned features

- Read text files, normal PDFs, scanned PDFs and images
- Use OCR only when a page has little or no selectable text
- Answer using only the relevant parts of the document
- Show the source of each answer
- Say "I don't know, use your brain, man!" when the answer isn't in the document

It will support printed English text only, not handwriting.

## Tools

| Purpose | Tool |
|---|---|
| Language | Python |
| Reading PDFs | PyMuPDF |
| Image cleaning | OpenCV |
| OCR | Tesseract |
| Embeddings | all-MiniLM-L6-v2 |
| Vector database | ChromaDB |
| LLM | Ollama + Llama 3.2 |
| Web page | Streamlit |

## Setup

These steps are for Windows PowerShell. Run them from the project folder:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

See [REQUIREMENTS.md](REQUIREMENTS.md) for the full plan.
