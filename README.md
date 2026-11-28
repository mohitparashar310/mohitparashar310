### Hi, I'm Mohit 👋

I build **LLM applications that show their work**: retrieval-augmented generation with citations, structured outputs that are validated, and evaluation sets that tell me whether a change actually helped.

By day I'm in **Tech Transformation at Bajaj Finance's AI Unit** in Pune, working on AI and analytics for lending and collections.

---

#### 🔍 [PolicyLens](https://github.com/mohitparashar310/PolicyLens): ask your health insurance policy, get the cited page
RAG over 11 Indian health insurance policy wordings. Answers in plain words and links every fact to the exact page of the PDF.
- Hybrid retrieval (BM25 + bge embeddings in Chroma), cross-encoder reranking and LLM query rewriting
- **Strict hit@5 71% → 93%** and **MRR 0.60 → 0.88** on a hand-built golden set; held-out test reported separately
- Profiled latency and cut retrieval **28 s → 7 s** with no loss in quality
- Gemini with a Groq fallback · FastAPI + pytest · Docker Compose · **[Live demo](https://policylens-mohit.streamlit.app)**

#### 💸 [Statement Insight](https://github.com/mohitparashar310/statement-insight): where did my money go?
Upload an Indian bank statement; every transaction is categorized by an LLM, with charts and a plain-English summary.
- Deduplicating merchants turns 163 transactions into 29, so a whole statement takes **one LLM call**
- pandas computes every number; the LLM only writes the words · **[Live demo](https://statement-insight-mohit.streamlit.app)**

#### 🎙️ [AI Voice Assistant](https://github.com/mohitparashar310/AI-Voice-Assistant)
A voice assistant on local LLMs (Mistral, LLaMA via Ollama) with speech recognition and conversation memory.

---

**Working with:** Python · LLM APIs (Gemini, Groq) · RAG · ChromaDB · Qdrant · LangChain · LangGraph · FastAPI · pytest · Docker · Streamlit · pandas · PySpark · SQL

**Learning now:** AI agents with LangGraph, tool calling, human-in-the-loop approvals and MCP, for my next project, an agent for loan document review.

📫 [LinkedIn](https://www.linkedin.com/in/mohit-parashar-781121262) · mohitdparashar310@gmail.com
