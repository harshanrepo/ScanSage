# ScanSage: OCR + RAG Learning Project Requirements

Status: planning, no code yet
Last updated: 2026-12-29

## 1. Goal

Learn OCR and RAG by building a small app that runs on my laptop:
**upload a scanned document, ask a question, get an answer with the page number it came from.**

This is for learning, not a product for real users.

## 2. Key terms

| Term | Meaning |
|---|---|
| OCR | Turns an image or scanned page into text |
| LLM | The AI model that writes the answer |
| RAG | Finds relevant text first, then gives it to the LLM to answer from |
| Chunk | A small piece of a document, such as a paragraph |
| Embedding | A list of numbers that represents the meaning of a text |
| Vector DB | Stores embeddings and finds the most similar ones |

## 3. How it works

```
Adding a document:
Scan/PDF -> OCR -> clean text -> chunks -> embeddings -> vector DB

Asking a question:
Question -> embedding -> find similar chunks -> LLM -> answer + page number
```

## 4. Constraints

- Free tools only, running locally (internet needed only for downloads)
- Laptop: Acer Aspire 3, 12th gen Intel i5, 8 GB RAM, no GPU
- English only
- Printed text only, no handwriting
- No private or real patient data, only sample documents

## 5. What the app must do

**Must have**
- [ ] Load a text file or a normal PDF
- [ ] Read scanned PDFs and images using OCR
- [ ] Use OCR only when a page has little or no selectable text (start with: under 50 characters)
- [ ] Split text into chunks and remember each chunk's page number
- [ ] Find the chunks most relevant to a question
- [ ] Answer using only those chunks
- [ ] Show the source with the answer: file name + page number for PDFs, file name + chunk text for text files and images
- [ ] Say "I don't know" when the answer is not in the document

**Nice to have**
- [ ] Simple web page for upload and questions
- [ ] Search across several documents
- [ ] Chat history

**Not included**
- Handwriting, other languages, user login, online hosting, training my own model

## 6. Tools

| Purpose | Tool | Why |
|---|---|---|
| Language | Python | Already know it |
| Read PDFs | PyMuPDF | Extracts text and turns pages into images |
| Clean images | OpenCV | Improves bad scans before OCR |
| OCR | Tesseract + pytesseract | Light, works without a GPU |
| Embeddings | all-MiniLM-L6-v2 | Small and fast; ChromaDB's default |
| Vector DB | ChromaDB | Easy to start with |
| LLM | Ollama + llama3.2:3b | About a 2 GB download; start with llama3.2:1b while building, then compare with 3b |
| Web page | Streamlit | Python only, no JavaScript needed |

Tesseract and Ollama are separate Windows programs. `pip` does not install them.

## 7. What to learn

**Before starting**
- [ ] Python: functions, files, lists, dictionaries
- [ ] Virtual environments and `pip`
- [ ] Basic idea of embeddings and similarity
- [ ] Basic prompt writing

**During the project**
- [ ] Chunk size and overlap
- [ ] Image cleaning: grayscale, threshold, straightening
- [ ] Checking whether a wrong answer came from OCR, search or the LLM

**Not needed now**
- JavaScript, LangChain, deep learning maths, model training

## 8. Phases

Rough times, at 1-2 hours a day. Total: about 5 weeks, so allow 6.

| Phase | Build | Done when | Time |
|---|---|---|---|
| 1 | Embedding test | Similar sentences score higher than unrelated ones | 2-3 days |
| 2 | RAG on a text file, then a normal PDF | It answers from my notes and shows the PDF page number | 1.5 weeks |
| 3 | OCR alone | A clear scan reaches 95% of words correct | 1 week |
| 4 | OCR + RAG | It answers from a scanned PDF with the page number | 1 week |
| 5 | Streamlit page + final testing | The 20-question test is complete | 1 week |
| 6 (optional) | FastAPI + JavaScript frontend | The same app works with my own web page | Later |

### Phase 1: Embedding test
- [ ] Create a virtual environment and install ChromaDB
- [ ] Turn about 10 sentences into embeddings
- [ ] Compare them and check that similar sentences score higher

### Phase 2: RAG on a text file, then a normal PDF
- [ ] Install Ollama and download `llama3.2:1b`
- [ ] Load a text file and split it into chunks of about 150 words, with a 30-word overlap
- [ ] Store the chunks in ChromaDB, set to cosine distance
- [ ] Find the top 3 chunks for a question
- [ ] Send only those chunks to the LLM and show the source
- [ ] Say "I don't know" without calling the LLM when the best match is too weak
- [ ] Load a normal PDF with PyMuPDF and save each chunk's page number
- [ ] Write the first 10 test questions and record the results

Keep chunks short: all-MiniLM-L6-v2 ignores text after about 256 tokens.

### Phase 3: OCR alone
- [ ] Install Tesseract and pytesseract
- [ ] Print and scan a few pages of the PDF used in Phase 2
- [ ] Turn the scanned pages into images and run OCR
- [ ] Compare the OCR text with the original PDF text
- [ ] Try grayscale, threshold and straightening, and keep only what helps

### Phase 4: OCR + RAG
- [ ] Check each page: use its own text, or OCR if it has under 50 characters
- [ ] Send the OCR text through the Phase 2 steps, keeping page numbers
- [ ] Run the same 10 questions on the scan and compare with the Phase 2 results

### Phase 5: Streamlit page + final testing
- [ ] Build a page to upload a document and ask questions
- [ ] Show the answer and its source
- [ ] Write the other 10 questions and run all 20
- [ ] Compare `llama3.2:1b` with `llama3.2:3b`

## 9. How I will test it

Write 20 questions with known answers:
- 10 answered directly in the document
- 5 asking the same things in different words
- 5 whose answers are not in the document

Write the first 10 in Phase 2 (5 direct, 2 reworded, 3 not in the document) and the rest in Phase 5.
Rerun the questions after every change, such as a new chunk size, and write down the scores.

Targets for all 20 questions:
- **Search:** the right chunk is in the top 3 results for at least 12 of the 15 answerable questions
- **Answers:** at least 11 of those 15 answers are correct
- **"I don't know":** it says this for at least 4 of the 5 others

OCR target: at least 95% of words correct on a clear scan, compared with the original text

## 10. Risks

| Risk | Plan |
|---|---|
| Slow answers or low memory | Close other apps, use the 1b model, send only 3 chunks |
| Bad OCR on poor scans | Start with clear scans, then add image cleaning |
| The LLM makes things up | Strict prompt, skip the LLM when the match is weak, show the source, test unanswerable questions |
| Trying to learn too much at once | Finish one phase before starting the next |

## 11. Still to decide

- [ ] Document type (suggestion: study notes I have as a normal PDF, so I can print, scan and check the OCR against the original)
- [ ] Start date and hours per week
- [x] Project name: ScanSage (folder: `scansage`)
