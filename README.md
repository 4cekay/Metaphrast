# METAPHRAST

_An Offline Academic Analogizer with RAG and Semantic Structure Mapping_  
**(Fall 2026) IAT460: Generative AI & Computational Creativity**

---

## Overview

**METAPHRAST** is a prototype academic support tool aimed at boosting comprehension of dense formal exposition (currently grounded in an _OpenStax Chemistry 2e_ textbook corpus) by mapping the passage's underlying relational structure onto a familiar domain of the student's choice (e.g. _video games_).

For full system specifics, please see the full report in: IAT460_KCFedellaga_Metaphrast_FinalReport.pdf

Artifact: **Structured 4-Part Explanation** --- A scaffolded response containing `1. STORY`, `2. MAPPING`, `3. MISMATCHES`, and `4. PLAIN EXPLANATION`.

---

## Hardware & Environment Requirements

- **GPU (Required):** An **NVIDIA GPU with CUDA** is required. The current build loads `Phi-3-mini-4k-instruct` in 4-bit NF4 quantization via `bitsandbytes`, which is CUDA-only.
  - **Recommended VRAM:** $\ge 6\text{ GB}$ (minimum $\sim 4.5\text{ GB}$ VRAM for 4-bit Phi-3-Mini + the BGE embedder; $\ge 9\text{ GB}$ if setting `USE_4BIT = False`).
- **Python:** Python 3.10–3.12 recommended.
- **Disk Space:** $\sim 8\text{ GB}$ free for cached model weights (`Phi-3-mini-4k-instruct` is $\sim 7.6\text{ GB}$).

---

## Archive Structure

Ensure the following files remain in the same working directory when running the notebook:

```text
metaphrast/
├── metaphrast.ipynb                 # Main pipeline & Gradio demo notebook
├── openstax_chem2e_chunks.jsonl     # Pre-chunked OpenStax Chemistry 2e corpus (1,375 records)
├── cache/
│   └── chem2e_embeddings.npy        # (Optional) Precomputed corpus embeddings; auto-generated on first run
├── README.md                        # Setup & usage instructions
└── samples/                         # Sample outputs / evaluation logs (run_log.csv, run_outputs.jsonl)
```

---

## Setup & Installation

### 1. Create and Activate a Virtual Environment (Recommended for dependencies-sake; same as development environment)

```bash
python -m venv venv

# Windows (PowerShell / CMD)
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 2. Install PyTorch with CUDA Support

Install a CUDA-enabled build of PyTorch matching your system's CUDA version ([pytorch.org](https://pytorch.org/get-started/locally/)):

```bash
pip install torch --index-url https://download.pytorch.org/whl/cu124
```

### 3. Install Required Python Packages

The notebook does not include inline `!pip install` cells.
Please install all required dependencies before launching Jupyter/Colab:

```bash
pip install transformers accelerate bitsandbytes sentence-transformers numpy gradio jupyter
```

---

## Online vs. Offline Model Loading

METAPHRAST automatically detects whether `microsoft/Phi-3-mini-4k-instruct` and `BAAI/bge-small-en-v1.5` are already present in your local Hugging Face cache (`~/.cache/huggingface/hub`):

- **First Run (Online Required):** If the models are not yet cached, the notebook automatically downloads them on startup.
- **Subsequent Runs (Offline):** Once cached, `HF_HUB_OFFLINE=1` is set automatically so the entire pipeline runs 100% offline.
- **Manual Override (Optional):** Set the environment variable `METAPHRAST_OFFLINE=1` (force offline) or `METAPHRAST_OFFLINE=0` (force online) before starting Jupyter.

---

## Running the System

1. Place `openstax_chem2e_chunks.jsonl` in the same folder as the notebook (verify `CORPUS_PATH = "openstax_chem2e_chunks.jsonl"` in the **Settings** cell).
2. Open the notebook in Jupyter or VS Code and run all cells from top to bottom (automatic run all is possible; interaction only needed upon demo launch):
   - **Configuration & Device Check:** Verifies CUDA availability, VRAM, and offline cache status.
   - **Corpus & Embedder:** Loads and cleans the JSONL corpus (`1,329` active chunks after filtering out `exercises`, `key equations`, `summary`, and `glossary`) and loads or computes `cache/chem2e_embeddings.npy`.
   - **Structure Mapping & Pipeline:** Initializes the 19-pattern structure menu, slot validators, domain brief templates, and RAG prompt builder.
   - **Launch Demo:** Starts the Gradio interface at `http://127.0.0.1:7865` (pass `demo.launch(share=True)` if a public link is needed).

---

## Using the Gradio Demo

1. **Paste Academic Text:** Enter a confusing high-school/introductory chemistry passage (minimum 8 words; truncated at 300 words to fit the 4k context window).
2. **Enter Domain of Interest:** Type a familiar topic (e.g., `video games`, `cooking`, `public transit`).
3. **Click `1.) Analyze Passage & Check Domain Fit`:**
   - Inspect the extracted concept, matched abstract structure, candidate component mappings, and fit rating (`GOOD`, `PARTIAL`, or `POOR`).
     - (See final paper for reported vulnerabilities and mapping weaknesses)
   - Select your own domain (`[d]`), one of the ranked everyday fallback domains (`[0]`–`[2]`), or override (`[o]`).
4. **Choose Condition & Seed:** Select `RAG` (corpus-grounded) or `Baseline` (model-only) and set an integer seed for reproducibility.
5. **Click `2.) Generate an Explanation`:** Generates the 4-section structured analogy and records metrics to `RUN_LOG` (exportable via `save_log()` to `run_log.csv` and `run_outputs.jsonl`).

--
