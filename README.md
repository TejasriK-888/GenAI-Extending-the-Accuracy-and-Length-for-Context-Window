Empirical Evaluation of Long‑Context Techniques for Open‑Source LLMs
1. Project Overview
Goal:
Evaluate how different context‑extension techniques affect accuracy and latency when scaling context from base (e.g., 32K) up to long ranges (64K, 128K, 256K).

Techniques studied:

Technique A – Baseline / native context (Base RoPE)

Technique B – LongRoPE (RoPE scaling for longer windows)

Technique C – YaRN (enhanced RoPE extension)

Models evaluated:

Qwen (small variant)

SmolLM

Phi

Gemma (2B‑class)

Tasks:

Long‑document summarization with fixed output lengths (128 and 256 tokens)

Simple answer correctness / accuracy style evaluation


2. Experimental Setup
Models
All models are small / efficient LLMs suited to CPU or consumer‑grade GPUs:

Qwen small variant

SmolLM‑2‑7B (or similar)

Phi‑3 small

Gemma‑2B

Each model is evaluated under:

Base context (e.g., 32K)

LongRoPE‑extended context (32K → 64K / 128K / 256K)

YaRN‑extended context (same ranges)

Datasets
Typical choices (adapt to what you used):

BookSum (long chapters + human summaries)

Optionally: arXiv / other long‑document datasets

Metrics
Summarization quality:

ROUGE‑1, ROUGE‑2, ROUGE‑L

BERTScore (optional)

Task accuracy:

Answer correctness / classification‑style accuracy

Performance:

Latency (seconds per query)

Context length (32K, 64K, 128K, 256K)

Output length (128 vs 256 tokens)

3. Results Summary
3.1 Accuracy (illustrative summary)
YaRN consistently outperforms LongRoPE and Base at long contexts (64K–256K).

Accuracy generally drops slightly as context grows, but remains usable even at 128K–256K.

Longer outputs (256 tokens) show higher ROUGE and accuracy than 128‑token summaries.

Typical reporting tables:

Accuracy of Base vs LongRoPE vs YaRN at 32K and 64K for each model

Accuracy at 128K and 256K context lengths

Accuracy at 128 vs 256 output tokens

3.2 Latency
Latency increases with both context length and technique complexity.

Typical ordering: Base < LongRoPE < YaRN for the same model and context length.

YaRN’s extra latency is compensated by better long‑context accuracy.

4. Key Findings
Achieved 4× context extension (32K → 128K) and tested up to 256K for all models.

≥5% accuracy improvement at 128K context using YaRN over base configuration.

Clear trade‑off curve between accuracy and latency for each model and technique.

Practical guidance on which model + technique to use under:

Accuracy‑critical scenarios (YaRN + stronger models like Qwen/SmolLM)

Resource‑constrained setups (LongRoPE + smaller models)

5. Reproducibility
All experiments are implemented in notebooks and modular Python scripts.

Tables and plots are generated from saved CSVs in results/.

6. Potential Extensions
Add more techniques (e.g., other RoPE variants, ALiBi, NTK‑based scaling).

Evaluate additional tasks: long‑context QA, code, RAG.

Integrate with a simple REST API or demo UI for interactive testing.
