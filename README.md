<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Shimrith Raj" width="100%">
</picture>
</p>

I build Windows software and AI search, mostly in Rust. Both projects below are free to use and MIT-licensed.

## [Shimmy Optimizer](https://github.com/Shimrith-Raj/Shimmy-optimizer)

A free Windows app that shows memory, heat, storage and battery in plain language, then helps you fix what's wrong. It sits in the tray using about 30 MB. Deleted files go to the Recycle Bin by default, and every action is logged.

On ASUS laptops that support it, Shimmy also sets the fan mode and battery charge limit, and can run the laptop from the charger so the battery rests.

**[Download for Windows](https://github.com/Shimrith-Raj/Shimmy-optimizer/releases/latest)** · [Website](https://shimmy-optimizer.vercel.app) · Rust, Tauri 2, C#

<a href="https://github.com/Shimrith-Raj/Shimmy-optimizer"><img src="assets/shimmy-home.png" alt="Shimmy's home screen: 73% of memory in use, processor at 70 °C, 91 GB free on C: and the battery held at 41%" width="100%"></a>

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
- **Search and AI:** Qdrant, ONNX models through fastembed, BM25, rerankers
- **Web:** TypeScript, React, Next.js, Tailwind CSS, Axum
- **Testing and shipping:** proptest, GitHub Actions, Docker, NSIS installers
