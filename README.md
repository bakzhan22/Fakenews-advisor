# BiCAEF: code for "Auditing Evidence-Fused Explainable Misinformation Detection in Online Information Systems: A Case Study of Kazakhstan"

Code accompanying the manuscript

	⁠*Auditing Evidence-Fused Explainable Misinformation Detection in Online Information Systems: A Case Study of Kazakhstan* (manuscript ID futureinternet-4783592, under review in Future Internet, MDPI, 2026).

This repository contains the pipeline of the paper (Sections 3.2 and 4, Appendices A and B): offline generation of three explanation streams for a claim (commonsense, textual-stylistic and evidence-based) and of the search queries with the open-weight model GPT-OSS-120B (OpenAI; Ollama tag ⁠ gpt-oss:120b ⁠), hybrid retrieval over a local ChromaDB evidence base, and the BiCAEF classifier (multilingual-e5-large encoder with bidirectional claim–explanation cross-attention over the three explanation streams). The classifier class is named ⁠ AdvisorModel ⁠ in the code for historical reasons.



## Use of generative AI

The three explanation streams (commonsense, textual-stylistic, evidence-based) and the search queries are generated offline by the open-weight model **GPT-OSS-120B** (OpenAI; Ollama tag `gpt-oss:120b`) through the Ollama `/api/generate` endpoint. The generator receives only the claim and, for the evidence stream, the retrieved passages; no veracity label is supplied and the model is instructed not to issue a verdict. Temperature, top-p, maximum output length and seed are not set in the scripts, so the Ollama defaults apply. The prompt templates are in the generation scripts and in Appendix A.1 of the manuscript. No generative AI tool was used to write the manuscript text.

## Task

Binary claim verification: given a claim, predict REAL (class 1) or FAKE (class 0). Labels come from published fact-checking verdicts (FAKE) and from news reporting that was not debunked (REAL); the pipeline never sees the label during explanation generation.

## Repository structure

| File | Purpose |
| --- | --- |
| `bmwGpt2.py` | Indexes documents in ChromaDB and provides hybrid retrieval: dense search (multilingual-e5-large) + keyword search + Reciprocal Rank Fusion. |
| `generate_explanations.py` | Generates the commonsense and textual-stylistic explanations. Input: CSV files passed with `--stances` and `--bodies` (columns `Headline1`, `Body ID`, `articleBody`). |
| `generate_rag_explanations.py` | Generates the search query and the evidence-based explanation with ChromaDB retrieval. Same input format. Default output: `rag_explanations.csv`. |
| `prepare_dalel_dataset.py` | Generates or merges the explanations, removes verdict words, checks label leakage and validates the dataset. |
| `advisor.py` | Trains and evaluates the classifier (`AdvisorModel`). |
| `test_predict.py` | Generates explanations for new claims, loads a trained checkpoint and predicts. |
| `requirements.txt` | Python dependencies with the versions used in the experiments. |
| `supplementary/` | S1 instance-level test predictions, S2 shortcut and source-confound analysis script, S3 duplicate-detection script and the list of fact-checking domains (see `supplementary/README.md`). |

## Requirements

- Python 3.10;
- [Ollama](https://ollama.com) with `gpt-oss:120b` pulled locally (`ollama pull gpt-oss:120b`; set `OLLAMA_MODEL` to use another model);
- access to Hugging Face for the first download of `intfloat/multilingual-e5-large`;
- experiments were run on a single NVIDIA A100 SXM4 GPU (40 GB).

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

## Configuration

Create `.env` in the project root:

```dotenv
OLLAMA_HOST=http://localhost:11434
OLLAMA_MODEL=gpt-oss:120b
EMBEDDING_MODEL=intfloat/multilingual-e5-large
CHROMA_COLLECTION=gov_news_gemini
GOOGLE_API_KEY=unused   # required by bmwGpt2.py at start-up; any non-empty value
```

The retrieval parameters (`CHUNK_SIZE`, `PER_QUERY_K`, `FINAL_K`, `KEYWORD_K`, `RETRIEVAL_SCORE_THRESHOLD`, `MIN_EVIDENCE_CHUNKS`, `MIN_RRF_SCORE`) are read from `.env` and have defaults in `bmwGpt2.py`.

## Running the pipeline

1. Build the evidence index from documents placed in `data/` (`.csv`, `.xlsx`, `.txt`, `.pdf` with a text layer); the index is stored in `chromadb_gemini/`:

   ```bash
   python bmwGpt2.py
   ```

2. Generate the explanation streams:

   ```bash
   python generate_explanations.py      --stances <claims.csv> --bodies <bodies.csv> --output final_dataset_for_advisor.csv
   python generate_rag_explanations.py  --stances <claims.csv> --bodies <bodies.csv> --output rag_explanations.csv
   ```

3. Train and evaluate (the defaults reproduce the reported configuration of Table B1: seed 42, 15 epochs, batch size 16, learning rate 1e-5, weight decay 0.01, label smoothing 0.1, class weights 1.0/1.0, 6 frozen encoder layers, 256 tokens per stream; the checkpoint with the best validation Macro F1 is kept):

   ```bash
   python advisor.py --data_a final_dataset_for_advisor.csv --data_b rag_explanations.csv --save_path advisor_model_best.pt
   ```

   As reported in the manuscript, the learning-rate scheduler is advanced once per epoch, so the effective learning rate stays close to its initial value.

4. Predict on new claims:

   ```bash
   python test_predict.py --checkpoint advisor_model_best.pt --output test_predictions.csv
   ```

## Data and licence

The news texts were collected from publicly accessible sources and remain the property of their respective publishers; see the Data Availability Statement of the manuscript. Code is released under the MIT licence (see `LICENSE`).

## Funding

This research was funded by the Committee of Science of the Ministry of Science and Higher Education of the Republic of Kazakhstan, Grant AP26195591.
