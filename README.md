# ⛵ Odyssey RAG Quiz 🏺

Improving a small LLM's reading comprehension of Homer's *Odyssey* with retrieval-augmented generation.

The task: answer 30 multiple-choice questions about **Book X of the Odyssey** (Aeolus, the Laestrygonians, Circe) with [`google/flan-t5-small`](https://huggingface.co/google/flan-t5-small), a 77M-parameter model. Out of the box it scores **20%**, below the 25% you would get by guessing. With a retrieval pipeline over the chapter text, it reaches **76.67%** within the model's 512-token context, and **86.67%** when that limit is ignored.

This was my solution to the BIIE AI Initiative technical assessment (June 2025). The original brief, including the baseline per-question breakdown, is kept in [`ASSIGNMENT.md`](ASSIGNMENT.md).

> 📓 The full write-up, code and outputs are in [`Odyssey_Notebook.ipynb`](Odyssey_Notebook.ipynb).

---

## Results

| Approach | Context fed to the model | Top-k chunks | Accuracy |
|---|---|---|---|
| Baseline: question + options, no text ([`evaluation.py`](evaluation.py)) | none | – | 20.00% (6/30) |
| RAG + answer scoring by loss, **untruncated** | 1,151–2,382 tokens | 10 | **86.67%** (26/30) |
| RAG + answer scoring by loss, **precision-truncated to 512 tokens** | ≤ 512 tokens | 4 | **76.67%** (23/30) |

Questions still missed: Q5, Q10, Q11, Q21 by the untruncated model; those plus Q12, Q25, Q30 by the truncated one.

## Approach

1. **Chunking: sentence-level sliding window.** The chapter is split into sentences, then grouped into overlapping windows of 3 sentences (S0–S2, S1–S3, …), which gives 143 chunks. Paragraphs proved too long and noisy. Lines are meaningless in prose, since line breaks are typographic. Single sentences lacked context, and the overlapping window restores it.
2. **Embedding and search.** Chunks and questions are embedded with [`hkunlp/instructor-large`](https://huggingface.co/hkunlp/instructor-large) and indexed with **FAISS** (`IndexFlatL2`). The top-k nearest chunks are retrieved for each question.
3. **Prompt.** A plain, factual template, `Context: … / Question: … / Answer:`. Adding role or task instructions ("You are an expert of the Odyssey…"), to the prompt or to the embedding query, consistently *hurt* accuracy.
4. **Answer selection by likelihood, not by generation.** Instead of letting the model generate free text and string-matching it to an option, each of the 4 candidate answers is scored by the model's loss given the prompt. The option with the lowest loss wins. This removes the fragile parsing step of the baseline evaluation.
5. **Tuning k.** k is swept to find the smallest number of retrieved chunks that gives the best accuracy.

## The catch: the 512-token limit

The best configuration (86.67%) feeds flan-t5-small **1,151–2,382 tokens** per question (about 1,760 on average), 2–4.7× the context length it was trained on. T5's relative position buckets let it run on longer inputs without crashing, but nothing guarantees attention behaves well that far beyond its training length. A score this high for unclear reasons may not generalise.

The notebook also suggests a hypothesis for why it still works. flan-t5-small puts every token distance beyond 128 into a single relative-position bucket, so longer inputs may be less out of distribution *positionally* than they look.

So the notebook also presents a **robust variant**. It uses *precision truncation*: it measures exactly how many tokens the prompt template and question use, then fills the remaining budget with retrieved chunks, most relevant first, until 512 tokens are reached. This scores **76.67%**, and it plateaus from k = 4 on, as expected once the budget is full.

The notebook therefore presents two models: a "lucky" one at 86.67%, and a principled one at 76.67% that I would trust more on similar tasks.

## What else was tried

- **Larger LLMs:** no striking gain over flan-t5-small with well-structured inputs.
- **Other embedding models:** `instructor-large` gave the best balance between size and quality.
- **Paragraph-aware windows** that never cross paragraph boundaries: no noticeable improvement.
- **Domain-adaptive fine-tuning** on the full *Odyssey* ([`odyssey.txt`](odyssey.txt)) with a self-supervised objective: 15% of tokens in each chunk are corrupted and the model learns to reconstruct them. No improvement on the benchmark.

## Ideas for further work

- Per-question error analysis: is the answer actually in the retrieved chunks? That separates retrieval failures (improve the embedder or try cosine similarity) from comprehension failures (improve the reader).
- Other translations of the *Odyssey*, as extra or alternative context.
- A synthetic, human-verified question set generated with an LLM, for fine-tuning.
- Multi-hop retrieval.

---

## Repository contents

| File | Description |
|---|---|
| [`Odyssey_Notebook.ipynb`](Odyssey_Notebook.ipynb) | Main notebook: baseline, RAG pipeline, truncated variant, discussion |
| [`evaluation.py`](evaluation.py) | Baseline evaluation script provided with the assessment |
| [`OdysseyMCQ_balanced.json`](OdysseyMCQ_balanced.json) | The 30-question multiple-choice benchmark |
| [`The_Odyssey_chapter_10.txt`](The_Odyssey_chapter_10.txt) | Book X of the *Odyssey* (Samuel Butler translation, Project Gutenberg) |
| [`odyssey.txt`](odyssey.txt) | The full *Odyssey*, used for the fine-tuning experiment |
| [`requirements.txt`](requirements.txt) | Pinned Python environment |
| [`ASSIGNMENT.md`](ASSIGNMENT.md) | Original assessment brief and baseline report |

## Running it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab Odyssey_Notebook.ipynb
```

Developed with Python 3.13 on CPU. The first run downloads `flan-t5-small` and `instructor-large` from Hugging Face. To reproduce the 20% baseline on its own, run `python evaluation.py`.

## Acknowledgements

- Benchmark, chapter text and baseline script: BIIE AI Initiative technical assessment (MIT-licensed; see [`ASSIGNMENT.md`](ASSIGNMENT.md)).
- *The Odyssey* text: public domain, via [Project Gutenberg](https://www.gutenberg.org/).
- Gemini was used during development, mainly to help debug and write code.
