# NaVel — Interview Notes (draft)

> **Status:** bullet points from my resume only. Will be expanded later into a full interview guide, like the OmniYogi and Willow guides.
> **Last updated:** 2026-12-23
> **On my resume as:** "NaVel", a legal-tech product, at **Xemplar, Hyderabad** (Senior Software Engineer, Dec 2022 – Dec 2023)

**Legend:** 📄 = from my resume · 💡 = general background, not about my project · ❓ = fill in later

---

## 1. What the product was
- 📄 **NaVel** was a **legal-tech** product that **predicted Nuclear Verdicts**.
- 💡 A **nuclear verdict** is a US term for an unusually large jury award, commonly one over **$10 million**. Such awards are a big risk for insurers and defence lawyers, so predicting them is valuable.
- ❓ Who used it: insurers, law firms, claims teams? What did a user enter, and what did they get back?

## 2. Tech stack 📄
- **Backend:** Node.js, Python, Flask
- **Database:** MySQL
- **Frontend:** React.js
- **CI/CD:** Jenkins
- **AI and cloud (chatbot):** Amazon Lex, AWS Lambda, Pinecone (vector database), OpenAI APIs

## 3. What I did 📄
- **Built and integrated a machine learning model** into NaVel to predict nuclear verdicts, using Node.js, Python, MySQL and Jenkins.
- **Bulk prediction:** engineered a feature that generates verdict predictions for **thousands of records in a single API call**, using **multiprocessing**, which cut latency by **93.33%**.
- **AI chatbot:** built a chatbot that answers verdict-related questions using **RAG** and embeddings, with Node.js, Python, Flask, **Amazon Lex**, **AWS Lambda**, MySQL, **Pinecone** and **OpenAI APIs**.
  - ❓ Was the chatbot part of NaVel, or a separate product at Xemplar?
- **Dashboards:** built full-stack **admin and user dashboards** for managing verdict reports, both the frontend (React.js) and the backend (Node.js, MySQL).
- **Design:** designed **API contracts and data models** in architecture planning sessions, for long-term extensibility and performance.

## 4. Key numbers 📄
| What | Value |
|---|---|
| Bulk prediction latency cut | **93.33%** |
| Records per bulk API call | Thousands |
| Time on project | Dec 2022 – Dec 2023 (about 1 year) |

> ⚠️ 93.33% is a very exact number, so an interviewer will ask how it was measured. Know the before and after times (93.33% matches, for example, 15 minutes → 1 minute, or 60 s → 4 s).

## 5. Also mentioned in my notes
- My Level-2 introduction (in `Interview Requirement Gathering.md`) calls this the LegalTech project where I *"worked extensively with LLMs and integrated AI-powered capabilities into our backend services"*, in a **production** environment.
- It's my strongest story for the opening introduction: *"reducing bulk prediction API latency by 93% by implementing multiprocessing."*

## 6. Facts to fill in later ❓
| # | Question | My answer |
|---|---|---|
| 1 | What did the ML model take as input and return (probability, amount range, risk level)? Who built the model, me or a data science team? | |
| 2 | How did Node.js talk to the Python model: HTTP to Flask, a child process, a queue? | |
| 3 | Bulk prediction: what was slow before? Before and after times? How many processes or workers? | |
| 4 | Why multiprocessing and not threads or async (Python's GIL)? | |
| 5 | Chatbot: what data was in Pinecone (verdicts, case documents)? What did Amazon Lex do versus OpenAI? | |
| 6 | Was the chatbot live with real users? | |
| 7 | What did the dashboards show? Which roles existed? | |
| 8 | Where did the verdict data come from, and how much was there? | |
| 9 | Hosting: EC2, Lambda, containers? | |
| 10 | Team size and my role | |

## 7. Revision log
| Date | Change |
|---|---|
| 2026-12-23 | First notes, from my resume only |
