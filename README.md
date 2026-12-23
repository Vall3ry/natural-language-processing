# natural-language-processing
A structured, hands-on repository documenting my journey through Natural Language Processing,from core text preprocessing and TensorFlow sequence models to fine-tuning African-language Transformers—culminating in an end-to-end **Dholuo Named Entity Recognition (NER)** project.

## Capstone Project: Dholuo Entity Extractor (`09-dholuo-ner-capstone`)
* **Problem:** Most NLP tools struggle with low-resource African languages due to limited labeled datasets and English-centric tokenizers.
* **Goal:** Automatically detect and classify **People (`PER`)**, **Locations (`LOC`)**, **Organizations (`ORG`)**, and **Dates (`DATE`)** from raw Dholuo news sentences.
* **Dataset:** `masakhane/masakhaner` (`luo` subset) via Hugging Face.
* **Approach:** Benchmarking a **TensorFlow Bidirectional LSTM** baseline against a fine-tuned **`AfroXLMR`** Transformer.

## Learning Roadmap & Progress Tracker
- [x] **[01. Text Preprocessing](./01-text-preprocessing)** — Cleaning, normalization, stopwords & Dholuo text nuances
- [ ] **[02. Tokenization](./02-tokenization)** — Word tokenization, sequence padding (`tf.keras`) & subword tokenizers
- [ ] **[03. Classical Representations](./03-classical-representations)** — Bag-of-Words, N-grams & TF-IDF
- [ ] **[04. Word Embeddings](./04-word-embeddings)** — Word2Vec, GloVe & TensorFlow Hub reusable embeddings
- [ ] **[05. Sequence Models (TensorFlow)](./05-sequence-models-tensorflow)** — RNN, LSTM, GRU & Bidirectional LSTMs
- [ ] **[06. Seq2Seq & Attention](./06-seq2seq-and-attention)** — Encoder-Decoder architecture & Attention mechanism
- [ ] **[07. Transformers & Hugging Face](./07-transformers-and-huggingface)** — Self-Attention, BERT & AfroXLMR
- [ ] **[08. Evaluation & Fine-Tuning](./08-evaluation-and-finetuning)** — Precision, Recall, F1-Score (`seqeval`) & error analysis
- [ ] **[09. Capstone Project](./09-dholuo-ner-capstone)** — Dholuo NER Extractor & interactive Gradio demo

## Repository Structure
```text
natural-language-processing/
├── README.md                          # Master roadmap, progress tracker & project showcase
├── .gitignore                         # Excludes large model weights, datasets & virtual envs
├── images/                            # Architecture diagrams, confusion matrices & demo screenshots
├── 01-text-preprocessing/             # Lesson notes + Dholuo text cleaning notebook
├── 02-tokenization/                   # Lesson notes + TensorFlow vs. AfroXLMR tokenizer notebook
├── 03-classical-representations/      # Lesson notes + TF-IDF baseline notebook
├── 04-word-embeddings/                # Lesson notes + Word2Vec & TF Hub embeddings notebook
├── 05-sequence-models-tensorflow/     # Lesson notes + TensorFlow Bi-LSTM sequence notebook
├── 06-seq2seq-and-attention/          # Lesson notes + Encoder-Decoder & Attention notebook
├── 07-transformers-and-huggingface/   # Lesson notes + Hugging Face pipelines & AfroXLMR notebook
├── 08-evaluation-and-finetuning/      # Lesson notes + Precision/Recall/F1 (seqeval) notebook
└── 09-dholuo-ner-capstone/            # Final modular project (src/train.py, src/predict.py, app.py)
