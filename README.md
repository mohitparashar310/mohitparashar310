### Hi, I'm Mohit 👋

I build **LLM applications where code checks the model's work**: agents whose decisions come from code, retrieval with page citations, structured outputs that are validated, and evaluation sets that tell me whether a change actually helped.

By day I'm in **Tech Transformation at Bajaj Finance's AI Unit** in Pune, working on AI and analytics for lending and collections.

---

#### 🏦 [LoanDesk](https://github.com/mohitparashar310/LoanDesk): an agentic loan desk where code owns the verdict
A credit officer picks a personal-loan application; LoanDesk reads the salary slip and bank statement, verifies the income, applies a 7-rule credit policy and drafts a decision memo.
- LLM extraction into strict Pydantic schemas; **every extracted number must appear in the PDF**, and income must agree across both documents
- **LangGraph** workflow with credit-manager approval (`interrupt`) for loans of ₹3 lakh+, a memo whose every number is checked, and a PII-masked audit log
- Officer chat agent over an **MCP server**: tool allowlist, made-up loan terms refused, per-applicant fact cache, verdict always from the policy check
- Held-out test set: **81/81 fields extracted, 9/9 correct verdicts and approval routing**, including a prompt-injected salary slip · 2.6 LLM calls per application · 76 tests
- Groq · Streamlit · **[Live demo](https://loandesk-mohit.streamlit.app)**

#### 🔍 [PolicyLens](https://github.com/mohitparashar310/PolicyLens): ask your health insurance policy, get the cited page
RAG over 11 Indian health insurance policy wordings. Answers in plain words and links every fact to the exact page of the PDF.
- Hybrid retrieval (BM25 + bge embeddings in Chroma), cross-encoder reranking and LLM query rewriting
- **Strict hit@5 71% → 93%** and **MRR 0.60 → 0.88** on a hand-built golden set; held-out test reported separately
- **Multi-turn chat:** follow-ups like *"and for ICU?"* are rewritten into self-contained questions with no extra LLM call, raising follow-up hit@5 **0.44 → 0.89**
- Profiled latency and cut retrieval **28 s → 7 s** with no loss in quality
- Gemini with a Groq fallback · FastAPI + pytest · Docker Compose · **[Live demo](https://policylens-mohit.streamlit.app)**

#### 💸 [Statement Insight](https://github.com/mohitparashar310/statement-insight): where did my money go?
Upload an Indian bank statement; every transaction is categorized by an LLM, with charts and a plain-English summary.
- Deduplicating merchants turns 163 transactions into 29, so a whole statement takes **one LLM call**
- pandas computes every number; the LLM only writes the words · **[Live demo](https://statement-insight-mohit.streamlit.app)**

#### 🎙️ [AI Voice Assistant](https://github.com/mohitparashar310/AI-Voice-Assistant)
A voice assistant on local LLMs (Mistral, LLaMA via Ollama) with speech recognition and conversation memory.

---

**Working with:** Python · LLM APIs (Gemini, Groq) · AI agents · LangGraph · MCP · tool calling · RAG · ChromaDB · Qdrant · LangChain · Pydantic · FastAPI · pytest · Docker · Streamlit · pandas · PySpark · SQL

**Learning now:** React and Next.js, to give my AI apps production front ends.

📫 [LinkedIn](https://www.linkedin.com/in/mohit-parashar-781121262) · mohitdparashar310@gmail.com
