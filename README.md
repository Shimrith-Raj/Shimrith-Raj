<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Shimrith Raj" width="100%">
</picture>
</p>

I build Windows software and AI, mostly in Rust and Python. All three projects below are free, and their code is public.

## [Shimmy Optimizer](https://github.com/Shimrith-Raj/Shimmy-optimizer)

A free Windows app that shows memory, heat, storage and battery in plain language, then helps you fix what's wrong. It sits in the tray using about 30 MB. Deleted files go to the Recycle Bin by default, and every action is logged.

On ASUS laptops that support it, Shimmy also sets the fan mode and battery charge limit, and can run the laptop from the charger so the battery rests.

**[Download for Windows](https://github.com/Shimrith-Raj/Shimmy-optimizer/releases/latest)** · [Website](https://shimmy-optimizer.vercel.app) · Rust, Tauri 2, C#

<a href="https://github.com/Shimrith-Raj/Shimmy-optimizer"><img src="assets/shimmy-home.png" alt="Shimmy's home screen: 73% of memory in use, processor at 70 °C, 91 GB free on C: and the battery held at 41%" width="100%"></a>

## [SRI-LANKA-GPT](https://github.com/Shimrith-Raj/SRI-LANKA-GPT)

A small language model that answers questions about Sri Lanka: its history, places, food, culture and wildlife. It runs offline on a laptop graphics card, with no web search. I fine-tuned Qwen2.5-1.5B on Wikipedia and public-domain books about Ceylon, then polished it on my own 4 GB RTX 3050.

**[Get the model](https://huggingface.co/shimmyyyyyyy/SRI-LANKA-GPT-1.5B-LoRA)** · [Training notebook](https://github.com/Shimrith-Raj/SRI-LANKA-GPT/blob/main/notebooks/train_sri_lanka_colab.ipynb) · Python, PyTorch, QLoRA, FastAPI

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/lanka-dark.svg">
  <img src="assets/lanka-light.svg" alt="Trained on 1.62 million words: 777,000 from 5 historical books and 847,000 from 664 Wikipedia articles. 1.5 billion parameters, running in 1.86 GB of GPU memory." width="100%">
</picture>

## [VectorForge RAG](https://github.com/Shimrith-Raj/Production-Grade-RAG-for-LLM-in-RUST)

A chatbot that answers questions about your PDFs and cites the passages it used. The backend is all Rust, with no Python. It searches by meaning and by keyword together, reranks the results on your own machine, and works with your own API key from OpenAI, Gemini, Anthropic and others.

**[Read the code](https://github.com/Shimrith-Raj/Production-Grade-RAG-for-LLM-in-RUST)** · Rust, Axum, Qdrant, Next.js

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/rag-dark.svg">
  <img src="assets/rag-light.svg" alt="40 search hits narrow to 10 after merging, 10 are reranked with their neighbours, and 5 passages are cited. Retrieval time went from 5,717 ms to 562 ms." width="100%">
</picture>

<sub>Retrieval time for a new question on a 1,064-page PDF, before and after tuning. The <a href="https://github.com/Shimrith-Raj/Production-Grade-RAG-for-LLM-in-RUST#-performance--benchmark-before-vs-after">full benchmark</a> is in the repo.</sub>

## What I work with

- **Desktop:** Rust, Tauri 2, the Windows API, C#, PowerShell
- **AI:** Python, PyTorch, Transformers, QLoRA fine-tuning, Qdrant, ONNX, BM25, rerankers
- **Web:** TypeScript, React, Next.js, Tailwind CSS, Axum
- **Testing and shipping:** proptest, GitHub Actions, Docker, NSIS installers
