# Hi, I'm Aniket

**AI Engineer** building LLM and voice agents, RAG systems, and the evaluations that show whether they work. I recently finished an AI/ML internship at Atlys, where I shipped scheduled AI employees to production inside the company's internal AI assistant. I like turning a vague problem into a small working system and reporting honestly how well it works.

Open to AI engineer, agent and forward-deployed engineering roles and internships. Based in Delhi / Gurugram, India.

---

## Experience

**AI/ML Intern, Atlys** (Aug 2026 – Oct 2026)

- **Gideon Employees:** persistent, named AI workers inside Gideon, Atlys's internal AI assistant. Users create an employee, write its instructions and set a schedule; cron-triggered runs read Slack channels and threads, report back, and save their output as memory for the next run. Shipped to production for every Atlys employee. Runs on Qwen, chosen because it was cheaper and good enough for summarising Slack.
- **Instrumentation agent:** turns a design and a PRD into an analytics event spec and flags misspelled event names, which had been splitting metrics across duplicate tables. A data engineer reviewed each test run; Qwen kept inventing events, so this agent moved to Claude Sonnet.
- **Agent-testing environment, World Gym (team of 4 interns):** I owned the schema, the database and the scenario generator, an event catalog that disrupts agent tasks such as hotel bookings, so agents are judged on real database records instead of their own claims.

---

## Featured projects

| Project | What it does | Stack |
|---|---|---|
| [Voice renter-intake agent](https://github.com/Aniket-Jaiswal2002/rental-agent) | Turns a messy English or Hinglish renter conversation into a confirmed profile and a grounded top-3 shortlist of (synthetic) Gurugram rentals. A structured profile is the agent's memory; it can't search until the renter confirms a read-back, and every listing fact is rendered from the data, not written by the model. 12 scripted eval conversations with deterministic checks: 9/12 passed on the first full pass, failures reported in the README. | Python · FastAPI · Groq (gpt-oss-120b, Whisper) · Pydantic · JavaScript |
| [ResearchMind](https://github.com/Aniket-Jaiswal2002/research-agent) | A tool-calling research agent over uploaded PDFs (FAISS) and the web (Tavily) that cites page numbers or URLs, searching the PDF first by design. Ships with a 31-task eval suite (tool choice, retrieval, citations, abstention, loops, prompt injection) comparing three agent versions, and exposes its tools as an MCP server. | LangChain · FastAPI · FAISS · FastEmbed · Groq · Tavily · MCP · React · Docker |
| [SHL Assessment Recommender](https://github.com/Aniket-Jaiswal2002/shl-assessment-recommender) | A stateless API that turns a vague hiring request into a shortlist from a 370-item catalog. Time-budget checks and URL validation run in plain code after the LLM was found to miscount. A replay harness runs 10 sample conversations. | Python · FastAPI · scikit-learn (TF-IDF) · Groq (LLaMA 3.3) |
| [AWS Customer Agreement RAG](https://github.com/Aniket-Jaiswal2002/AWS_RAG) | Q&A over a legal document with paragraph-aware chunking, and a refusal path that returns `ANSWER_NOT_IN_DOCUMENT` when the context is insufficient. | FastAPI · FAISS · FastEmbed · Groq · SQLite · Streamlit |
| [Credit card fraud detection](https://github.com/Aniket-Jaiswal2002/fraud-detection) | 284,807 transactions, 0.17% fraud. SMOTE on the training split only to avoid leakage; XGBoost reached 0.9792 AUC-ROC, and SHAP explains each prediction. | XGBoost · Random Forest · SMOTE · SHAP · FastAPI |
| [App Compiler](https://github.com/Aniket-Jaiswal2002/app-compiler) | A staged LLM pipeline that turns a plain-English app idea into DB, API, UI and auth schemas, with a code-based validator and a repair pass. | Next.js · TypeScript · Groq |

---

## Stack

- **Languages:** Python · TypeScript / JavaScript · SQL
- **AI / LLM:** tool-calling agents · voice agents (Whisper STT) · RAG · LangChain · MCP · agent evaluation · FAISS · FastEmbed · Groq (LLaMA, gpt-oss) · Qwen · Claude
- **ML:** XGBoost · Random Forest · scikit-learn · SMOTE · SHAP · pandas · NumPy
- **Backend:** FastAPI · REST APIs · SQLite · Slack and Notion APIs · pytest
- **Tools:** Docker · Git · GitHub Actions · Claude Code
- **Frontend:** React · Next.js · Streamlit

I work AI-first with Claude Code and review everything it writes before it ships.

---

## Certifications

- **Certification Program in Agentic Systems and Design:** iHUB DivyaSampark, IIT Roorkee (with Masai)
- **Generative AI and LLMs:** IBM (Coursera, Jul 2026)
- **Foundations of AI and Machine Learning:** Coursera (Jul 2026)
- **Cloud Computing:** NPTEL, IIT Kharagpur
- **Problem Solving (Intermediate):** HackerRank · [Verify](https://www.hackerrank.com/certificates/2cfae15a7a75)
- **Scientific Computing with Python:** freeCodeCamp · [Verify](https://www.freecodecamp.org/certification/ANIKET__JAISWAL/python-v9)

---

## Elsewhere

- [Sakshi Interiors](https://sakshiinteriors.in): website I built and deployed for a family business
- ResearchMind's live demo is paused (hosting trial ended); it runs locally with Docker, see the repo.

---

aniketjaiswal112002@gmail.com · [LinkedIn](https://linkedin.com/in/aniketjaiswal-ai)
