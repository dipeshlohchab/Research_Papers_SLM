# Scientific Small Language Model (SLM) — From Scratch

*A domain-focused transformer language model built end-to-end in a single research notebook.*

This repository contains the full development notebook for a **scientific-focused Small Language Model (SLM)** trained entirely from scratch.
The project covers the entire pipeline: tokenizer design, data processing, model architecture, training loop, evaluation, and text generation.

The notebook demonstrates how to build a functional GPT-style transformer model without relying on high-level libraries or pretrained checkpoints.

---

## 📘 Repository Contents

### **`scientific-slm.ipynb`**

The main notebook containing:

* Full tokenizer creation (BPE)
* Data loading and preprocessing (45,000+ arXiv papers)
* Transformer implementation (causal decoder-only)
* Training loop (mixed precision + grad accumulation)
* Checkpointing and validation
* Generation utilities and sampling strategies
* Evaluation (perplexity, token-level accuracy, repetition metrics)

This notebook is self-contained and documents the entire workflow from raw text to a trained scientific SLM.

---

## 🔬 Project Overview

The goal of this project is to explore **building a domain-specific language model from scratch**, using clean scientific text.
Instead of fine-tuning an existing model, the entire system—tokenizer, architecture, training logic—was implemented manually to make the training pipeline transparent and fully customizable.

### **Data**

The dataset consists of **45,000+ arXiv research papers** across domains such as physics, astronomy, mathematics, computer science, and biology.

Pipeline steps included:

* PDF ingestion
* Text extraction
* Normalization and cleanup
* Chunking into 1024-token windows
* Tokenization and sharded dataset creation

The final dataset is ~20–30GB of scientific text.

---

## 🧠 Model Architecture

The model is a hand-written, GPT-style decoder-only transformer with:

* **239M parameters**
* **12 transformer blocks**
* **12-head causal self-attention**
* **768-dim embedding width**
* **1024-token context window**
* Learned token + positional embeddings
* Residual connections and LayerNorm
* Feed-forward MLP per block
* Final projection over vocabulary logits

All components (attention mask, residual pathways, forward pass, etc.) were implemented manually in PyTorch.

---

## ⚙️ Training Workflow

The notebook implements a complete training system:

* **Mixed-precision training (fp16)**
* **Gradient accumulation** for long sequences
* **Cosine learning-rate schedule with warmup**
* **Checkpointing + resume support**
* **Validation loss + perplexity tracking**
* **Generation sampling** (top-k/top-p/temperature)

Training was performed in Kaggle environments using T4 GPUs.

---

## 📈 Evaluation

The notebook includes evaluation utilities for:

* Perplexity on a held-out validation set
* Token-level accuracy
* Repetition and diversity metrics
* Qualitative generation tests

These tools allow rapid assessment of training progress and model behavior.

---

## 📡 How to Use the Notebook

### **1. Upload / load your dataset**

The notebook expects tokenized shard files and metadata.
If you’re starting fresh, you can plug in your own dataset or adapt the pipeline.

### **2. Run the cells sequentially**

The notebook is structured into:

1. Setup + imports
2. Tokenizer creation
3. Data loader + sharded LM dataset
4. Model architecture
5. Training loop
6. Evaluation and text generation
7. Saving and exporting checkpoints

### **3. Modify the model or hyperparameters**

The architecture is modular, so you can:

* Scale dimensions
* Add rotary embeddings
* Replace LayerNorm with RMSNorm
* Integrate FlashAttention
* Extend context length

---

## 🚀 Model Checkpoints

If you wish to explore or reuse the trained model, it is available on HuggingFace:

🔗 **Model:** *YOUR MODEL LINK HERE*
🔗 **Notebook:** *YOUR GITHUB NOTEBOOK LINK HERE*

---

## 📌 Goals for Version 2

Future improvements planned:

* Larger and more diverse scientific datasets
* Rotary positional embeddings
* RMSNorm support
* FlashAttention-2 integration
* More sophisticated decoding
* Extended context window
* Broader scientific evaluation suite

---

## 🤝 Contributing / Discussions

This is a research-focused project.
If you’re working on:

* tokenizer design,
* scientific LMs,
* from-scratch transformer implementations, or
* data engineering for large text corpora,

feel free to open a discussion or reach out.

---

## 📜 License

This project is provided for research and educational use.
Refer to the repository license for details.


* A **shorter README**,
* A **technical whitepaper-style README**, or
* A **HuggingFace model card** based on the same project.

Just tell me the style.
