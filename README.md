# Hi, I'm Sudhir Kumar Rajput

I build safe English–Hindi LLM systems for healthcare: RAG agents, evaluation pipelines, fine-tuned models and the datasets behind them. I'm a PhD researcher in AI for healthcare at AcSIR and CSIR-CSIO, Chandigarh, and was an ICMR Senior Research Fellow from 2022 to 2025.

[LinkedIn](https://www.linkedin.com/in/sudhir-rajput-565a82149) · [Google Scholar](https://scholar.google.com/citations?user=jGuO3zUAAAAJ)

## Selected work

### MaCareRaG: safety-first agentic RAG for maternal health
An assistant in development for conversations in English, Hindi and Hinglish. It combines FAISS, BM25 and knowledge-graph retrieval with cross-encoder reranking, and checks for danger signs with rules before anything else. In a small 25-message pilot, the safety layer caught all 18 emergencies and refused none of the 7 routine questions.

`LangGraph` `FAISS` `BM25` `FastAPI` `Streamlit` `LangSmith`

### MaCare-QA: English–Hindi maternal health question answering
A corpus of 102,683 instances: 80,059 question–answer pairs and 22,624 utterances from 7,267 patient–doctor dialogues. It combines real consultations with LLM-generated pairs from PubMed, Wikipedia and Hindi video transcripts. A rubric-based LLM judge filtered the PubMed pairs. I also benchmarked five open LLMs, and giving them five examples raised every model's score.

`Python` `LangChain` `Gemini` `LLM-as-a-judge` · With Rishemjit Kaur, manuscript in preparation

### PetOS: AI companion for pet owners
A full-stack product in development. It has a FastAPI backend with retrieval over pgvector, safety rules for symptom triage, and Hindi and Hinglish voice input, plus separate Next.js apps for owners and operators. Built with AI-assisted development.

`FastAPI` `PostgreSQL + pgvector` `Redis` `Next.js` `TypeScript` `Docker` · Private repository, happy to walk through it

### [human-academic-writing](https://github.com/Rock8090/human-academic-writing)
An open-source agent skill and Claude Code plugin that helps researchers revise papers honestly. Three read-only reviewer agents check style, whether any facts changed, and whether each citation is real, using Crossref and arXiv.

`Python` `Agent Skills` `Claude Code`

### [AgriQA_generation](https://github.com/Rock8090/AgriQA_generation)
A sample of Hindi farming question–answer pairs generated from a YouTube expert programme.

`Hindi NLP` `Synthetic data`

## Publications

- [Leveraging Synthetic Data for Question Answering with Multilingual LLMs in the Agricultural Domain](https://arxiv.org/abs/2507.16974), arXiv 2025 (co-author)
- [A Study and Fabrication of SMA Based 3D Printed Adaptive Gripper](https://doi.org/10.1109/STCR51658.2021.9588838), IEEE STCR 2021 (first author)

## What I work with

| Area | Tools |
|---|---|
| LLMs and fine-tuning | PyTorch, Hugging Face Transformers, PEFT, LoRA and QLoRA, Llama, Mistral, Qwen, Gemini |
| RAG and agents | LangGraph, LangChain, FAISS, BM25, pgvector, cross-encoder reranking, guardrails |
| Evaluation | LLM-as-a-judge rubrics, RAGAS, LangSmith, Recall@k, MRR, nDCG, significance testing |
| Data | PubMed and MediaWiki APIs, BeautifulSoup, Selenium, AssemblyAI, Pandas |
| Engineering | Python, FastAPI, Streamlit, PostgreSQL, Redis, Docker, TypeScript, Next.js |
