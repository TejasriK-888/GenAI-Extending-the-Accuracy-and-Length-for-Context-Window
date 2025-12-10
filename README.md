
# Empirical Evaluation of Long‑Context Techniques for Open‑Source LLMs

## 1. Project Overview

**Goal**

Evaluate how different context‑extension techniques affect **accuracy** and **latency** when scaling context from a base length (e.g., 32K) up to longer ranges (64K, 128K, 256K).

**Techniques Studied**

- **Technique A – Base RoPE**  
  Native / baseline context handling of each model.
- **Technique B – LongRoPE**  
  RoPE scaling approach for extending context windows.
- **Technique C – YaRN**  
  Enhanced RoPE‑based extension for long contexts.

**Models Evaluated**

- Qwen (small variant)  
- SmolLM (e.g., SmolLM‑2‑7B)  
- Phi (e.g., Phi‑3 small)  
- Gemma (2B‑class, e.g., Gemma‑2B)

**Tasks**

- Long‑document summarization with fixed output lengths (**128** and **256** tokens)  
- Simple answer‑correctness / accuracy‑style evaluation

---

## 2. Experimental Setup

### 2.1 Models

All models are **small / efficient LLMs** suitable for CPU or consumer‑grade GPUs:

- Qwen small variant  
- SmolLM‑2‑7B (or similar)  
- Phi‑3 small  
- Gemma‑2B  

Each model is evaluated under:

- **Base context** (e.g., 32K, native RoPE)  
- **LongRoPE‑extended context** (32K → 64K / 128K / 256K)  
- **YaRN‑extended context** (same ranges)

### 2.2 Datasets

Typical long‑document datasets (adapt to what you actually used):

- **BookSum** – long chapters with human‑written reference summaries  
- Optional: **arXiv** or other long‑document datasets for additional experiments  

### 2.3 Metrics

**Summarization quality**

- ROUGE‑1  
- ROUGE‑2  
- ROUGE‑L  
- BERTScore (optional)

**Task accuracy**

- Answer correctness / classification‑style accuracy

**Performance**

- Latency (seconds per query)  
- Context length: **32K, 64K, 128K, 256K**  
- Output length: **128 vs 256 tokens**

---

## 3. Results Summary

### 3.1 Accuracy (High‑Level)

- **YaRN** consistently outperforms **LongRoPE** and **Base** at long contexts (64K–256K).  
- Accuracy generally drops slightly as context length increases, but remains usable even at **128K–256K**.  
- Longer outputs (**256 tokens**) achieve higher ROUGE and accuracy than **128‑token** summaries.

Typical reporting tables:

- Accuracy of **Base vs LongRoPE vs YaRN** at **32K** and **64K** for each model  
- Accuracy at **128K** and **256K** context lengths  
- Accuracy at **128 vs 256** output tokens  

### 3.2 Latency

- Latency increases with both **context length** and **technique complexity**.  
- Typical ordering for a fixed model and context:  
  **Base < LongRoPE < YaRN**  
- YaRN’s extra latency is compensated by **better long‑context accuracy**.

---

## 4. Key Findings

- Achieved **4× context extension** (32K → 128K) and tested up to **256K** for all models.  
- Obtained **≥5% accuracy improvement at 128K** context using **YaRN** over the base configuration.  
- Characterized a clear **accuracy–latency trade‑off** for each model and technique.  
- Derived practical guidance on which **model + technique** to use under different constraints:
  - **Accuracy‑critical** scenarios: YaRN + stronger models (e.g., Qwen, SmolLM).  
  - **Resource‑constrained** setups: LongRoPE + smaller models.

---

## 5. Reproducibility

- All experiments implemented in **notebooks and modular Python scripts**.  
- Results (metrics per run) saved as **CSV files** under a `results/` directory.  
- Tables and plots (accuracy vs context, latency vs context, 128 vs 256 output length) are generated directly from these CSVs.

---

## 6. Potential Extensions

- Add more long‑context techniques:
  - Other RoPE variants, ALiBi, NTK‑based scaling, hybrid attention, etc.  
- Evaluate additional tasks:
  - Long‑context QA, code understanding, retrieval‑augmented generation (RAG).  
- Integrate best‑performing setups into:
  - A simple **REST API** endpoint.  
  - A lightweight **demo UI** for interactive long‑context testing.
```
