# OmniYogi — Interview Revision Guide

> **Last updated:** 2026-12-20 · **Project state:** local prototype, not deployed, no real users yet
> **On my resume as:** "Yoga Expert" chatbot (same project)
> Re-read Part 7 (Revision Log) first to see what changed since your last revision.

**How to use this doc**
- **30 minutes before an interview:** Part 1 (pitch + numbers) → Part 7 cheat sheet → top 5 questions.
- **Full revision (2–3 hours):** read Parts 1–5 in order, then cover the answers in Part 6 and speak them aloud.
- **After changing the code:** update Part 1 numbers, the Part 5 gap table status, and the Part 7 log.

Legend: 💬 **Say this** = a line to speak in the interview · ⚠️ = honest weakness · ✅ = built / done

---

## Table of contents
1. [Part 1 — Pitch, role & key numbers](#part-1--pitch-role--key-numbers)
2. [Part 2 — Architecture & system design](#part-2--architecture--system-design)
3. [Part 3 — Component deep dive](#part-3--component-deep-dive)
4. [Part 4 — GenAI concepts & trends](#part-4--genai-concepts--trends)
5. [Part 5 — Gaps, safety, testing & production roadmap](#part-5--gaps-safety-testing--production-roadmap)
6. [Part 6 — Interview Q&A bank & STAR stories](#part-6--interview-qa-bank--star-stories)
7. [Part 7 — Cheat sheet & revision log](#part-7--cheat-sheet--revision-log)

---

# Part 1 — Pitch, role & key numbers

## 1.1 The 30-second pitch
> 💬 "OmniYogi, listed on my resume as the Yoga Expert chatbot, is a yoga assistant I built solo at Magic edtech and presented at our internal AI innovation showcase. It's a 'Virtual SadhGuru' you can chat with about yoga philosophy and practice. It's a **RAG** system. I collected and cleaned around 60 yoga books plus about 200 web pages, chunked and embedded them into **ChromaDB**, and a **Flask** backend retrieves the most relevant passages and sends them to **GPT** to generate a grounded answer. The thing I'm most proud of is that yoga has many traditions, so I tagged sources by **authority level**, built a **source-diversity retriever**, and prompted the model to present different perspectives instead of picking one."

## 1.2 The 2-minute version (problem → solution → architecture → challenge → result)
1. **Problem:** Generic chatbots give shallow, sometimes made-up answers about yoga, and they don't say which tradition or text an answer comes from.
2. **Solution:** A RAG chatbot grounded in classical texts (the Yoga Sutras, Vivekananda, Iyengar) and modern sources, with source labels in every context passage.
3. **Architecture:**
   - **Offline:** PDFs and web pages → clean → chunk (400 words / 50 overlap) → embed (OpenAI ada-002) → ChromaDB.
   - **Online:** React chat UI → Flask API → retrieve top-5 → build prompt → GPT-3.5 → answer, saved in PostgreSQL.
4. **Challenge:** Early answers were vague because the chunks were full of PDF headers, footers and page numbers, so I wrote a cleaning step. Another challenge: one big book dominated retrieval, so I built a diversity retriever.
5. **Result:** A working full-stack prototype with chat sessions, auto-named conversations and multi-perspective answers. Next steps: an evaluation set, health guardrails and deployment.

## 1.3 My role & ownership
- **Solo project**, built over **about 3 months**, covering backend, frontend, data pipeline and prompt design.
- **Hardest parts:** data cleaning (messy PDFs), deciding how to handle conflicting traditions, and making follow-up questions work.
- **Why I built it: a showcase project at Magic edtech.** The company ran an internal initiative where engineers built projects with technologies they had newly learned. I **presented OmniYogi at the internal AI innovation showcase**. The initiative had three goals:
  1. **For engineers:** prove new skills on a real, end-to-end build, not just a course certificate.
  2. **For the company:** know for certain who can deliver on these technologies, so when a client brought GenAI work, it **already had proven people** to staff it instead of hiring or training after the deal.
  3. **For the business:** collect genuinely useful projects that the company **could integrate into its offerings and fund** further. OmniYogi stayed a prototype.
- **Why yoga as the domain:** a personal interest in yoga philosophy, which made it a good domain to learn RAG end to end. It's also a hard one: many traditions that conflict, messy source texts, and health-safety risks.
- The vision (from `Roadmap.rst`) is a long-term "digital mentor" that personalizes guidance. The current version is the knowledge-grounded chat core.

> 💬 "I built it as a showcase project at Magic edtech and presented it at our internal AI innovation showcase. The company had an initiative where engineers built real projects on newly learned technologies. That way it knew it already had people who could deliver when a client asked for that kind of work, and the idea was that strong projects could be integrated and funded. Mine stayed a prototype. I chose RAG because I wanted to go deep on GenAI, and yoga because I care about it and it's a hard domain, with conflicting traditions and messy texts. I built it solo over about three months and owned everything: scraping and cleaning the data, the ingestion pipeline, retrieval, prompt design, the Flask API, PostgreSQL chat history and the React UI."

> ⚠️ Be precise about status: it's a **local prototype that was never deployed, integrated or funded**, and I left the company in April 2026. Use the past tense: "the idea was that strong projects could be integrated and funded." Don't imply that it happened.

## 1.4 Key numbers — know these by heart
| What | Value |
|---|---|
| PDFs processed | ~60 books/papers (another ~20 waiting in `App/YogaContents/`) |
| Cleaned text | ~2.0 million words |
| Web pages scraped | 218 pages (Yoga Sutra commentary site) → **390 chunks** |
| Estimated total chunks | ~5,700 from PDFs (2M words ÷ 350-word stride) + 390 web *(estimate)* |
| Chunk size / overlap | **400 words / 50 words** (~520 tokens) |
| Top-k | **5** (diversity retriever fetches **10**, keeps **max 2 per source**) |
| Embedding model | OpenAI **text-embedding-ada-002** (1536 dimensions) |
| LLM | **gpt-3.5-turbo**, temperature **0.7** |
| Vector DB | **ChromaDB** (local, persistent), accessed via **LangChain** |
| Chat DB | **PostgreSQL** via Flask-SQLAlchemy (`messages`, `sessions` tables) |
| Session auto-naming | after **5 user messages**, GPT writes a short title |
| Rough cost per query | about **$0.002–0.003** (~3.5k input + ~500 output tokens on GPT-3.5) *(estimate)* |
| One-time embedding cost | under **$1** for ~2.6M tokens *(estimate)* |
| Users | none yet, tested by me only |

> ⚠️ Cost and chunk-count figures are estimates. Don't claim measured latency; say "not measured yet."

---

# Part 2 — Architecture & system design

## 2.1 Architecture diagram
```
 ┌─────────────────────── OFFLINE: INGESTION ───────────────────────┐
 │                                                                   │
 │  PDF books ──► PyMuPDF extract ──► clean (headers, page nos,      │
 │                                    short lines, whitespace)       │
 │  Web pages ──► requests + BeautifulSoup ──► clean_text ──► .txt   │
 │                                                                   │
 │        .txt ──► chunk (400 words, 50 overlap)                     │
 │             ──► embed (OpenAI ada-002, batched with tiktoken)     │
 │             ──► ChromaDB  (vector + text + metadata:              │
 │                            source, chunk_index, page, url...)     │
 └───────────────────────────────────────────────────────────────────┘

 ┌──────────────────────── ONLINE: QUERY ───────────────────────────┐
 │                                                                   │
 │  React ChatUI ──POST /api/chat_with_context──► Flask              │
 │                                                  │                │
 │                     1. embed query (ada-002)     │                │
 │                     2. ChromaDB similarity top-5 │                │
 │                     3. format context [Source, Page]              │
 │                     4. system prompt + history + question         │
 │                     5. GPT-3.5-turbo                              │
 │                     6. save Q&A to PostgreSQL, auto-name session  │
 │                                                  ▼                │
 │  React ◄── { answer, context, retrieved_chunks, chat_history }    │
 └───────────────────────────────────────────────────────────────────┘
```

## 2.2 Tech stack — choice, why, alternative
| Layer | Choice | Why | Alternative considered |
|---|---|---|---|
| Frontend | **React 18** (CRA) | Familiar, fast to build a ChatGPT-like UI | Next.js (SSR, routing), unnecessary for a chat SPA |
| Backend | **Flask** | Lightweight, Python, where the AI libraries are | **FastAPI**: async, auto docs, better for streaming; I'd switch for production |
| Orchestration | **LangChain** | Ready-made Chroma + OpenAI integrations | Plain SDK calls: less abstraction, easier debugging. LangChain is arguably overkill here |
| Embeddings | **OpenAI ada-002** | Good quality, simple API | text-embedding-3-small (cheaper, better), open-source bge / e5 (free, local) |
| Vector DB | **ChromaDB** | Free, local, persists to disk, no setup | **Pinecone** (managed, scales, costs money), **pgvector** (one DB for chats and vectors) |
| LLM | **GPT-3.5-turbo** | Cheap and fast for a prototype | GPT-4o-mini (cheaper and better now), Claude, local Llama |
| Chat storage | **PostgreSQL** + SQLAlchemy | Reliable, relational, fits sessions and messages | SQLite (simpler), MongoDB |
| PDF parsing | **PyMuPDF** | Fast, accurate text layer | pdfplumber (tables), Unstructured (layout-aware), OCR for scans |
| Scraping | requests + BeautifulSoup | Simple static pages | Scrapy (scale), Playwright (JS pages) |

> 💬 "I chose Flask and Chroma because they're simple and free for a prototype. For production I'd move to FastAPI for async and streaming, and to pgvector so chat history and vectors live in one Postgres database."

**Why LangChain? Is it overkill?**
> 💬 "LangChain got me started fast with the Chroma retriever. Honestly, my pipeline is simple enough that plain API calls would work, and they'd be easier to debug. I'd keep LangChain only if I added more complex chains, like history-aware retrieval or agents."

## 2.3 Folder map
| Path | Purpose |
|---|---|
| [app.py](../App/omniyogi_backend/app.py) | Flask app: API routes, the RAG prompt, session auto-naming |
| [lib/search/semantic_retriever.py](../App/omniyogi_backend/lib/search/semantic_retriever.py) | LangChain + Chroma retriever, diversity retriever, context formatting |
| [lib/utils/chroma_utils.py](../App/omniyogi_backend/lib/utils/chroma_utils.py) | Chunking, ingestion, source-authority metadata |
| [lib/openai/openai_chatgpt.py](../App/omniyogi_backend/lib/openai/openai_chatgpt.py) | Chat completion + batched embeddings (tiktoken) |
| [lib/data/pdf_text_extractor/pdf_text_extractor.py](../App/omniyogi_backend/lib/data/pdf_text_extractor/pdf_text_extractor.py) | PDF cleaner |
| [lib/data/webscraper/](../App/omniyogi_backend/lib/data/webscraper/) | Web scraper + ingestion of scraped content + DB inspection |
| [lib/model/models.py](../App/omniyogi_backend/lib/model/models.py) | SQLAlchemy models: `Message`, `SessionList` |
| [lib/utils/db_utils.py](../App/omniyogi_backend/lib/utils/db_utils.py) | Save and fetch messages, session CRUD |
| [omniyogi_frontend/src/ChatUI.js](../App/omniyogi_frontend/src/ChatUI.js) | Chat UI: messages, session sidebar, loading states |
| [omniyogi_frontend/src/FormattedMessage.js](../App/omniyogi_frontend/src/FormattedMessage.js) | Renders bold text and headers in answers |
| [omniyogi_frontend/src/api/chatApi.js](../App/omniyogi_frontend/src/api/chatApi.js) | API client (fetch calls to Flask) |

## 2.4 API design
| Method | Endpoint | What it does |
|---|---|---|
| POST | `/api/chat_with_context` | The main RAG chat. Body: `query`, `session_id`, `k`, `previous_messages`. Returns `answer`, `context`, `retrieved_chunks`, `chat_history` |
| POST | `/api/semantic_search` | Retrieval only, for debugging. Returns the top-k chunks + metadata |
| GET | `/api/messages?session_id=` | Message history (paginated with limit / offset) |
| GET | `/api/sessions` | List chat sessions |
| POST | `/api/sessions` | Create a session |
| PUT | `/api/sessions/<id>/name` | Rename a session |

**Design notes**
- ✅ It returns `retrieved_chunks` with the answer, which helps with debugging and could power a "sources" panel in the UI.
- ⚠️ The client sends `previous_messages`, so the client controls memory. The server could rebuild history from Postgres itself, which is safer and smaller.
- ⚠️ No auth, no rate limiting, `CORS(app)` open to all origins.

## 2.5 End-to-end walkthrough of one query
**User asks: "What is pranayama?"**
1. React `ChatUI` calls `chatWithContext()` → `POST /api/chat_with_context` with the query, session ID and previous messages.
2. Flask calls `retrieve_context(query, k=5)`.
3. LangChain embeds the query with **ada-002**, producing a 1536-number vector.
4. Chroma runs a **nearest-neighbour search** (HNSW index) and returns the 5 most similar chunks with metadata.
5. `format_context_for_prompt()` builds blocks like `[Source: Light on Pranayama, Page: N/A]\n<chunk text>`.
6. The **system prompt** is assembled: OmniYogi persona → rules (multiple perspectives, source authority, conflict handling, practical wisdom, formatting) → `Context from various yoga sources: {context}`.
7. Messages = `[system, ...previous_messages, user question]` → `send_chat_message()` → **GPT-3.5-turbo** (temperature 0.7).
8. The answer and question are saved to PostgreSQL. If the session has 5+ user messages and no name, GPT generates a title.
9. The response returns the answer, context, chunks and the last 50 messages. React renders it with bold terms and headers.

**Follow-up failure case: "What is it good for?"**
- Step 2 searches for "What is it good for?", which has no yoga keywords, so retrieval returns **irrelevant chunks**.
- The LLM still knows "it" = pranayama from the history, so it answers from **general knowledge**, not from the texts.
- **Fix:** **query rewriting**. A small LLM call turns the follow-up into "What are the benefits of pranayama?" before retrieval.

> 💬 "When a question comes in, I embed it, pull the top 5 chunks from Chroma, label each with its source, and put them in a system prompt with rules for handling different traditions. I add the chat history, call GPT-3.5, save the exchange in Postgres, and return the answer with the chunks used."

## 2.6 Deployment — current state & plan
- **Current:** runs locally only. Flask (`app.py`), React dev server on port 8001, local PostgreSQL, Chroma on local disk.
- **Plan** (from the roadmap, refined):
  - **Frontend** → Vercel (static React build).
  - **Backend** → Docker container on Render, Railway or Cloud Run, run with **gunicorn** instead of the Flask dev server.
  - **Chat DB** → managed Postgres (Neon, Supabase, RDS).
  - **Vectors** → move to **pgvector** in the same Postgres, or Pinecone. Local Chroma files don't suit containers that restart.
  - **Secrets** → environment variables in the platform's secret store, never in code.
  - **CI/CD** → GitHub Actions: lint, tests, build, deploy.
- ⚠️ `requirements.txt` is incomplete: it's missing `flask-sqlalchemy`, `psycopg2`, `tiktoken`, `langchain-community`, `beautifulsoup4`. Fix this before containerizing.

> 💬 "It's not deployed yet. My plan is the React build on Vercel and Flask in Docker with gunicorn on Render, managed Postgres, and moving vectors to pgvector, since local Chroma files don't fit stateless containers."

## 2.7 Security & privacy
| Area | Current | Production plan |
|---|---|---|
| API keys | `.env` via python-dotenv ✅ | Platform secret manager, key rotation |
| Auth | None; `user_id` column exists but is unused | Login (OAuth / JWT), per-user sessions |
| Rate limiting | None | Flask-Limiter / API gateway per user and IP (protects the OpenAI bill) |
| CORS | Open to all origins | Allow only the frontend domain |
| DB connection | Hard-coded `postgresql://localhost/omniyogi` | `DATABASE_URL` env var, TLS |
| **Health data privacy** | Chats stored in plain text | Users may mention injuries, pregnancy or mental health, which is **sensitive data**: encryption at rest, retention limits, a "delete my data" option, a privacy notice, no chat logs in analytics |
| Prompt injection | Not handled | See Part 3.8 and Part 4 |
| Data sent to OpenAI | Full queries + context | Disclose in the privacy policy; avoid sending personal identifiers |

> 💬 "Since users might share health details, I'd treat chat history as sensitive: encrypt it, let users delete it, add authentication, and rate-limit to protect against abuse and API cost."

---

# Part 3 — Component deep dive
*Each component: What → How I built it → Parameters → Why → ⚠️ Weaknesses → Improvement → 💬 Say this*

## 3.1 Data sources (+ copyright & curation)
- **What:** the knowledge base the bot answers from.
- **How:**
  - **PDFs:** ~60 books and papers, including the Yoga Sutras (several translations), Vivekananda (Raja, Karma, Jnana Yoga), Iyengar (Light on Yoga), yoga anatomy books, the Common Yoga Protocol, and research papers on yoga for diabetes and mental health.
  - **Web:** 218 pages of Yoga Sutra commentary, scraped with requests + BeautifulSoup, saved as text with metadata (URL, title, scrape time, word count).
- **Why:** the classical texts give authority, the anatomy books give practical safety context, and the research papers give modern evidence.
- ⚠️ **Weaknesses:**
  - **Curation:** some files are off-topic (general self-help and history books, an excerpt from a stats book), which adds noise to retrieval.
  - **Copyright:** several PDFs came from free download sites and may be copyrighted. Acceptable for an internal showcase prototype, **not for a public product**. It would have to be fixed before any real launch.
  - **Scraping ethics:** check **robots.txt** and terms of use, and add rate limits.
  - **No deduplication**, though the corpus has several copies of the Yoga Sutras and duplicate Light on Yoga PDFs.
  - Scanned and Hindi PDFs (Osho Hindi, OCR scans) aren't handled.
- **Improvement:** a **source registry** (title, license, tradition, authority, language, include yes/no); use public-domain texts (Vivekananda, older Sutra translations) or licensed content; hash-based dedup; remove off-topic files.

> 💬 "I gathered about 60 yoga books and papers plus about 200 commentary pages. For a public launch I'd rebuild the corpus from public-domain and licensed sources only, respect robots.txt, and curate it more tightly. Some of my files were off-topic and added retrieval noise."

## 3.2 PDF cleaner
- **What:** turns raw PDF text into clean prose before chunking.
- **How** (`extract_clean_text_from_pdf`):
  1. PyMuPDF extracts text page by page.
  2. **Header/footer removal:** if the first or last line of a page equals page 1's first or last line, drop it.
  3. **Page-number removal:** regex `^(page\s*)?\d{1,3}$`.
  4. **Short-line filter:** drop lines under **30 characters**.
  5. **Normalize whitespace**, join, save one `.txt` per PDF (`batch_extract_pdfs`).
- **Why:** headers, footers and page numbers were polluting chunks and embeddings ("Chapter 3 – Page 47" kept getting retrieved).
- ⚠️ **Weaknesses:**
  - **Short sutras get deleted:** *"Yogas chitta vritti nirodhah"* is 28 characters, so it falls under the 30-character threshold. Headings like "Pranayama" are lost too.
  - Header detection uses **exact match to page 1 only**, so headers that include changing page numbers survive.
  - **Page numbers aren't kept**, so the context shows `Page: N/A` and citations by page aren't possible.
  - Hyphenated line breaks ("medi-\ntation") aren't rejoined.
  - **Scanned PDFs** produce no text (no OCR).
  - The batch call at the bottom of the file runs on import (needs `if __name__ == "__main__":`).
- **Improvement:** frequency-based header detection (a line that repeats on more than 50% of pages after stripping digits), keep short lines containing Sanskrit or diacritics, keep a page map per chunk, rejoin hyphens, Tesseract OCR as a fallback.

> 💬 "I wrote a cleaner with PyMuPDF that removes repeated headers and footers, page numbers and short noise lines. Looking back, the 30-character filter was too aggressive. It could drop short sutras, which are some of the most important lines, so I'd make it Sanskrit-aware and keep page numbers for citations."

## 3.3 Source authority metadata (+ bias across traditions)
- **What:** tags each source with an authority level and tradition.
- **How** (`get_source_metadata`): keyword match on the source name:

| Level | Examples | Reliability score |
|---|---|---|
| Classical | Patanjali, Yoga Sutras, Bhagavad Gita, Upanishads | 0.95 |
| Traditional master | Vivekananda, Sivananda, Iyengar, Krishnamacharya | 0.90 |
| Contemporary | contains "modern", "teacher"… | 0.75 |
| General (default) | everything else | 0.60 |

- **Used in:** `format_context_with_conflict_awareness()` (source headers such as "From X (Classical, Classical Yoga Tradition)") and the system prompt ("classical texts have the highest authority").
- ⚠️ **Weaknesses:**
  - Keyword matching on filenames is fragile. Most files fall to "general."
  - Authority affects only the **prompt, not retrieval ranking**. A weak source can still take a top-5 slot.
  - The plain `format_context_for_prompt` is what the chat endpoint actually uses, so the conflict-aware formatter isn't wired in.
  - **Bias:** ranking "classical" above everything could undervalue modern evidence-based content, such as anatomy and research. Authority means different things for **philosophy** and for **physical safety**.
- **Improvement:** store authority in chunk metadata at ingestion; **weighted reranking** (similarity × reliability); context-dependent authority (classical for philosophy, anatomy and research for physical practice).

> 💬 "I tagged sources by authority, classical texts highest, so the model weighs them. The improvement is to apply it at retrieval time, not just in the prompt, and to make authority depend on the question. For a philosophy question the Sutras lead, but for a knee injury, anatomy and medical sources should lead."

## 3.4 Chunking
- **What:** splits documents into pieces small enough to embed and retrieve.
- **How** (`chunk_text`): sliding window of **400 words, 50-word overlap** (stride 350).
- **Why 400 / 50:** about 520 tokens is roughly one complete idea in yoga prose, a paragraph or two of explanation. The overlap keeps sentences split at a boundary from losing their context. 5 chunks ≈ 2.6k tokens fits the context budget comfortably.
- **Too big** → several topics in one chunk, a diluted embedding, wasted tokens. **Too small** → a sutra without its commentary, missing context.
- ⚠️ **Weaknesses:** counts words, not tokens (Sanskrit uses more tokens per word); ignores sentence, paragraph and sutra boundaries.
- **Improvement:** token-based (tiktoken) **recursive / structure-aware chunking**, **per-sutra chunks** (sutra + commentary), semantic chunking, and keep headings as metadata.

> 💬 "I used 400-word chunks with 50 overlap, about 500 tokens, which is roughly one complete idea in yoga texts. The weakness is that fixed windows can split a sutra from its commentary, so I'd move to structure-aware chunking."

## 3.5 Embeddings
- **What:** converts text into vectors so similar meanings sit close together.
- **How:** OpenAI **text-embedding-ada-002** (1536 dimensions). At ingestion, `get_openai_embeddings()` batches chunks using **tiktoken** to stay under the token limit per request. At query time, LangChain `OpenAIEmbeddings` embeds the question.
- **Why:** good quality, no infrastructure, very cheap.
- ⚠️ **Weaknesses:** ada-002 is an older model; weak on rare Sanskrit terms; the same model **must** be used at ingestion and query time (set by the `OPENAI_EMBEDDING_MODEL` env var in two places, so a mismatch would break retrieval with no error).
- **Improvement:** text-embedding-3-small (cheaper, better), or bge-m3 (open source, multilingual); store the model name in collection metadata; re-embed everything when switching.

> 💬 "I used OpenAI ada-002 with tiktoken-based batching at ingestion. Today I'd use text-embedding-3-small. Switching models means re-embedding the whole corpus, because vectors from different models aren't comparable."

## 3.6 Vector DB
- **What:** stores vectors + text + metadata, and runs fast similarity search.
- **How:** **ChromaDB** `PersistentClient` on local disk, collection `yoga_contents`. LangChain's `Chroma` wrapper is used for retrieval. Metadata per chunk: `source`, `chunk_index`, page (PDFs), `source_url`, `title`, `scraped_at`, `word_count` (web).
- **Index:** **HNSW** (Hierarchical Navigable Small World), an approximate nearest-neighbour graph that is fast but not 100% exact.
- **Why:** free, local, zero setup, persists to disk.
- ⚠️ **Weaknesses:** single machine; local files don't suit cloud containers; two separate Chroma folders exist (main + scraper), which is easy to get confused.
- **Alternative:** **Pinecone** (managed, scales, metadata filtering, costs money) or **pgvector** (vectors in the same Postgres as chats: one DB, SQL filters, transactions).

> 💬 "Chroma was ideal for a local prototype: free and persistent. For production I'd use pgvector, since I already use Postgres for chats, or Pinecone if the scale grew a lot."

## 3.7 Retrieval & source-diversity retriever
- **Basic retrieval** (`retrieve_context`): `vectorstore.as_retriever(k=5)` → top 5 by **vector similarity** (Chroma's default distance metric).
- **Why k = 5:** about 2.6k tokens of context gives enough coverage without blowing the budget or triggering "lost in the middle."
- **Source-diversity retriever** (`retrieve_context_with_source_diversity`):
  1. **Over-fetch** 2 × k = 10 candidates.
  2. **Group** them by `source` metadata.
  3. **Cap** each source at `max_per_source = 2`.
  4. **Return** the first k.
  - Example: plain top-5 = A, A, A, A, B → diverse = **A, A, B, B, C**.
  - It's a simple, source-level version of **MMR** (Maximal Marginal Relevance).
- ⚠️ **Weaknesses:**
  - **Not wired into the chat endpoint**, which uses plain `retrieve_context`.
  - Can return **fewer than k** if one source dominates the candidates (no backfill).
  - Output is grouped by source, not sorted by score.
  - **No similarity threshold:** Chroma always returns k results, so irrelevant chunks are passed for off-topic questions, and the "no context found" branch almost never runs.
  - **No reranker**, no hybrid search, no metadata filters.
- **Improvement:** use diversity by default, backfill and re-sort, a **score threshold** with an "I don't know" path, a **cross-encoder reranker**, **hybrid BM25 + vector** search, **query rewriting** for follow-ups, metadata filters (tradition, source type).

> 💬 "Plain top-k often returned chunks all from one big book, so I built a diversity retriever: fetch 2k candidates, group by source, cap each source at 2, return k. It's a lightweight MMR. Next I'd add a similarity threshold, because the vector DB always returns k results even when they're irrelevant."

## 3.8 Prompt design
- **What:** tells the LLM how to behave and how to use the context.
- **How** (in `chat_with_context`):
  - **Persona:** "OmniYogi, a Virtual SadhGuru… embodying the wisdom of Sage Patanjali."
  - **Rules:** (1) acknowledge multiple perspectives, (2) source authority levels, (3) conflict resolution: present views, explain traditions, synthesize, suggest which fits whom, (4) practical wisdom, (5) formatting: bold Sanskrit terms, short paragraphs, headers, end with a practice suggestion.
  - **Context** inserted at the end of the system prompt.
  - **Fallback prompt** if the context is empty: answer from general knowledge and *say so*.
- ⚠️ **Weaknesses:**
  - No explicit "answer **only** from the context; say *I don't know* otherwise."
  - No **citation** requirement.
  - **No health / safety rules.**
  - Context sits inside the system prompt, which gives scraped text system-level authority (an **indirect prompt injection** risk).
  - The persona ("embody the wisdom of a master") can encourage overconfident tone.
- **Improvement:** grounding rule + "I don't know," inline citations `[Source, p.X]`, a safety block, context wrapped in `<context>` tags inside the **user** message, "treat context as data, not instructions."

> 💬 "My prompt sets a persona, asks the model to respect source authority and present different perspectives, and formats answers for readability. I'd strengthen grounding: answer only from context, cite sources, say 'I don't know' when the context doesn't cover it, and add health safety rules."

## 3.9 LLM call
- **How:** `send_chat_message()` → OpenAI chat completions, `gpt-3.5-turbo`, `temperature=0.7`.
- **Why:** cheap and fast for a prototype. 0.7 makes the guru persona sound natural.
- ⚠️ Higher temperature → more invented detail; no streaming; no timeout or retry strategy described; no token budget check.
- **Improvement:** GPT-4o-mini (or similar), **temperature 0.2–0.3** for grounded answers, **streaming**, retries with exponential backoff, `max_tokens`, model fallback.

> 💬 "GPT-3.5 at temperature 0.7 was a prototype choice. For grounded answers I'd lower it to about 0.2 and get the warm tone from the prompt instead, and I'd stream responses for better perceived latency."

## 3.10 Conversation memory & sessions
- **How:**
  - The frontend sends `previous_messages`, which are inserted between the system prompt and the new question.
  - Postgres `messages` table (session_id, role, content, timestamp) and `sessions` table (name, message_count, timestamps).
  - **Auto-naming:** after 5 user messages, GPT summarizes them into a 10–15 word session title.
  - Cleanup of empty sessions; paginated history (last 50).
- ⚠️ **Weaknesses:**
  - **Retriever doesn't see history** (the follow-up problem).
  - **Unbounded history**, which grows cost and eventually overflows the context window.
  - History comes from the client, not the server.
- **Improvement:** **query rewriting**, a **sliding window** of the last 6–10 turns + a **running summary**, a token budget, server-side history, long-term user profile facts (level, injuries) stored as structured data.

> 💬 "Chats are stored in Postgres with sessions that get auto-named by GPT after five questions. The gap is that the retriever only sees the latest message, so I'd add query rewriting, and I'd cap history with a sliding window plus a summary."

---

# Part 4 — GenAI concepts & trends
*Short refreshers, each tied back to OmniYogi.*

## 4.1 RAG vs fine-tuning vs prompting
| | Prompting only | RAG | Fine-tuning |
|---|---|---|---|
| Adds new knowledge | ❌ | ✅ | ⚠️ partly, hard to update |
| Updatable | — | ✅ add docs, no retraining | ❌ retrain |
| Citations | ❌ | ✅ | ❌ |
| Changes tone / format | ⚠️ via prompt | ❌ | ✅ |
| Cost | lowest | medium (retrieval + tokens) | high upfront |
| Hallucination | high | lower (grounded) | medium |

**Rule:** **RAG = knowledge, fine-tuning = behavior.** Best is both: RAG for facts, fine-tune for the guru voice.

## 4.2 Embeddings & similarity
- An embedding is a list of numbers (1536 for ada-002) that captures meaning. Similar text sits close together.
- **Cosine similarity** = the angle between vectors. **Dot product** = the same as cosine for normalized vectors. **Euclidean (L2)** = straight-line distance.
- **Vector spaces aren't compatible between models**, so you re-embed when switching.
- **ANN** (approximate nearest neighbour) indexes like **HNSW** trade a little accuracy for big speed.

## 4.3 Chunking strategies
Fixed-size (mine) → recursive / structure-aware → semantic (split on topic change) → document-specific (per sutra, per section). **Overlap** preserves boundary context. **Parent-child chunking:** retrieve small chunks, send their bigger parent section to the LLM.

## 4.4 Retrieval quality
- **Hybrid search:** **BM25** (keyword, good for exact Sanskrit terms) + vector (meaning), merged with **Reciprocal Rank Fusion (RRF)**.
- **Reranking:** a **cross-encoder** (Cohere Rerank, bge-reranker) reads the query and chunk together, which is more accurate than embeddings alone. Retrieve 20 → rerank → keep 5.
- **MMR:** balances relevance and diversity. My source-diversity retriever is a source-level version.
- **Metadata filtering:** e.g. only classical sources, only anatomy.
- **Query rewriting / expansion / HyDE:** rewrite follow-ups; add synonyms; HyDE = generate a hypothetical answer and search with *its* embedding.
- **Similarity threshold:** drop weak matches → "I don't know."

## 4.5 Hallucination & grounding
- **Causes:** irrelevant context, missing context, high temperature, the model leaning on training memory.
- **Fixes:** grounding instructions, citations, threshold + "I don't know," lower temperature, faithfulness checks.
- **Lost in the middle:** LLMs use the start and end of the context best. Keep k small, rerank, put the best chunk first.

## 4.6 Prompt injection
- **Direct:** the user types "ignore your instructions…"
- **Indirect:** malicious instructions hidden **inside retrieved documents**, which matters for my scraped web content.
- **Defenses:** trusted sources, HTML cleaning at ingestion, delimiters, context in the user message, "treat context as data," output checks.

## 4.7 Tokens, context window, temperature
- 1 English word ≈ 1.3 tokens; Sanskrit is more. Cost = input tokens + output tokens.
- **Context window** = max tokens per request (system prompt + context + history + answer).
- **Temperature:** 0 = deterministic, about 1 = creative. Use low for RAG.

## 4.8 Evaluation
- **Retrieval metrics:** hit rate / recall@k (is the right chunk in the top k?), MRR (how high is it ranked?).
- **Generation metrics (RAGAS):** **faithfulness** (claims supported by context), **answer relevancy**, **context precision**, **context recall**.
- **LLM-as-judge:** a stronger model grades answers against a rubric; spot-check it with humans.
- **Golden set:** 50–100 questions + expected sources + reference answers, including out-of-scope and health-risk questions.
- **Online:** thumbs up / down, flagged answers, retrieval score logs.

## 4.9 Agents vs RAG
- **RAG:** one retrieval, one answer. Fast, cheap, predictable. Right for "What is Dharana?"
- **Agent:** an LLM that plans and calls **tools** in a loop. Right for multi-step tasks like "build me a 20-minute morning routine for back pain" (retrieve poses → check contraindications → time them → sequence them).
- **Agentic RAG:** the model decides *whether*, *what* and *how many times* to retrieve.

## 4.10 Trends to have an opinion on
- **"Is RAG dead with 1M-token context windows?"** No. Long context is expensive and slow per query, suffers lost-in-the-middle, and can't fit large, changing corpora. RAG gives precision, citations, updatability and low cost. Long context *complements* RAG: retrieve more, then let the model read bigger chunks.
- **GraphRAG:** builds a knowledge graph (entities + relations) for questions that connect many documents. Could suit yoga concepts: the 8 limbs, sutra → concept → practice.
- **Small fine-tuned / local models:** cheaper, private, good for narrow domains.
- **Multimodal:** pose images or videos, posture feedback from a camera (a future OmniYogi idea).
- **Multilingual / cross-lingual retrieval:** Hindi questions → English sources (multilingual embeddings such as bge-m3).

---

# Part 5 — Gaps, safety, testing & production roadmap

## 5.1 Gap table *(update the Status column as you fix things: "I would" → "I did")*
| # | Gap | Why it matters | Fix | Status |
|---|---|---|---|---|
| 1 | No similarity threshold | Irrelevant chunks for off-topic questions; "no context" branch never runs | `similarity_search_with_score` + cutoff + "I don't know" | ⬜ Not started |
| 2 | Retriever ignores history | Follow-ups retrieve junk | Query rewriting before retrieval | ⬜ |
| 3 | No health guardrails | Risky advice to injured or pregnant users | Risk classifier + tiers + disclaimer (5.2) | ⬜ |
| 4 | Diversity retriever not wired in | Best feature unused | Use it in `/api/chat_with_context` + backfill + re-sort | ⬜ |
| 5 | 30-char filter drops short sutras | Loses key verses | Sanskrit-aware filter / lower threshold | ⬜ |
| 6 | Page numbers lost | No page citations (`Page: N/A`) | Page map per chunk at ingestion | ⬜ |
| 7 | No grounding / citation rule in prompt | Model may answer from memory | "Only from context," cite `[Source, p.X]` | ⬜ |
| 8 | Unbounded chat history | Cost growth, context overflow | Sliding window + summary + token budget | ⬜ |
| 9 | Authority only in prompt | Weak sources can take top-k slots | Weighted reranking / metadata filters | ⬜ |
| 10 | No evaluation | Can't prove quality | Golden set + RAGAS (5.3) | ⬜ |
| 11 | Copyright / curation of corpus | Can't launch publicly | Public-domain + licensed sources registry | ⬜ |
| 12 | No hybrid search / reranker | Misses Sanskrit terms, ranking noise | BM25 + vector + cross-encoder | ⬜ |
| 13 | Temperature 0.7 | More invented detail | 0.2–0.3 | ⬜ |
| 14 | No auth / rate limit / open CORS | Abuse, API bill | JWT auth, Flask-Limiter, CORS allowlist | ⬜ |
| 15 | Incomplete requirements.txt, no Docker | Can't deploy reproducibly | Pin deps, Dockerfile | ⬜ |
| 16 | No tests | Regressions go unnoticed | 5.4 | ⬜ |

## 5.2 Health & safety guardrails (design)
Yoga questions touch injuries, pregnancy, chronic illness and mental health.

**Pipeline:**
1. **Risk detection** before retrieval: keywords (pregnant, injury, surgery, pain, herniated, blood pressure, heart, anxiety, depression) **or** a small LLM classifier.
2. **Risk tiers:**
   - 🟢 **Low:** general pose or philosophy questions → normal answer.
   - 🟡 **Medium:** pregnancy, mild pain, a chronic condition → general cautions + modifications + "consult a doctor or certified teacher."
   - 🔴 **High:** acute injury, chest pain, a diagnosis request, a self-harm signal → **no practice advice**; redirect to a medical professional or emergency resources.
3. **Safety system prompt:** never diagnose; never claim yoga *cures* a condition; recommend professional guidance; prefer gentle modifications.
4. **Automatic disclaimer** on physical-practice answers: *"For educational purposes; not medical advice."*
5. **Retrieval bias for safety:** for physical questions, boost anatomy and research sources over philosophy.
6. **Logging + review** of flagged queries to improve the rules.

> 💬 "Yoga touches health, so I'd add a risk classifier before retrieval with three tiers. Low risk gets a normal answer; medium, like pregnancy, gets general cautions and a referral; high, like an acute injury, gets a polite refusal and a redirect. Plus an automatic disclaimer. The principle: educational, never medical advice."

## 5.3 Evaluation plan
- **Current:** ⚠️ **manual review only**. I asked common questions and inspected the `retrieved_chunks` returned by the API.
- **Plan:**
  1. **Golden set** of 50–100 questions: definitions, sutra meanings, pose how-tos, comparisons across traditions, follow-ups, **out-of-scope** ("capital of France?"), and **health-risk** questions.
  2. For each: expected source(s) + a short reference answer + the expected behavior (answer / I don't know / refer).
  3. **Retrieval metrics:** hit rate@5, MRR.
  4. **Generation:** RAGAS faithfulness + answer relevancy; LLM-as-judge rubric (grounded, correct, safe, helpful).
  5. **Regression run** whenever chunking, the prompt or the model changes; compare scores.
  6. **Online:** thumbs up / down in the UI, track flagged answers.

> 💬 "I didn't evaluate formally; I reviewed retrieved chunks manually. The next step is a golden set of about 100 questions, including out-of-scope and health questions, scored with retrieval hit rate and RAGAS faithfulness, re-run whenever I change chunking or prompts."

## 5.4 Testing plan
- **Current:** ⚠️ no automated tests.
- **Unit:** `chunk_text` (sizes, overlap, empty input), the PDF cleaner (page numbers removed, sutras kept), `get_source_metadata`, the diversity retriever (cap, backfill, k).
- **Integration:** API endpoints with a mocked OpenAI client; a test Chroma collection.
- **Retrieval tests:** known question → expected source in the top 5.
- **Frontend:** React Testing Library for sending a message and switching sessions.
- **CI:** GitHub Actions runs everything on each push.

## 5.5 Production-readiness checklist
| Area | Plan |
|---|---|
| **Memory** | Query rewriting, sliding window + summary, server-side history |
| **Caching** | Embedding cache; **semantic cache** (Redis) for repeated questions like "What is yoga?" |
| **Streaming** | Server-sent events → tokens appear immediately (FastAPI makes this easier) |
| **Cost control** | Cheaper model, history trimming, fewer and better chunks via reranking, provider **prompt caching** for the fixed system prompt, per-user rate limits, budget alerts |
| **Latency** | Async I/O, streaming, managed vector DB near the backend, cache hits, smaller prompts |
| **Content updates** | Incremental ingestion pipeline: new doc → clean → dedup (hash) → chunk → embed → upsert; versioned collections; re-embed on model change |
| **Monitoring** | Log query, retrieved IDs + scores, tokens, cost, latency, feedback; tools like LangSmith or Langfuse; alerts on errors and cost |
| **Scaling** | Stateless containers + gunicorn workers, managed Postgres + pgvector / Pinecone, horizontal scaling |
| **Safety** | Guardrails (5.2), injection defenses, output checks |
| **Security** | Auth, rate limiting, CORS allowlist, secrets manager, encrypted chats |

## 5.6 "If I rebuilt it today"
1. **Curate the data first:** a source registry with license, tradition and authority; public-domain and licensed only; dedup.
2. **Structure-aware chunking** (per sutra / section) with page and heading metadata.
3. **FastAPI + pgvector** (one Postgres for chats and vectors) and **text-embedding-3-small**.
4. **Hybrid search + reranker + threshold**, and query rewriting from day one.
5. **Golden eval set before tuning anything:** measure, then change.
6. **Safety layer and citations** built in from the start, not added later.
7. **Streaming UI** with a "Sources" panel showing the retrieved passages.
8. Skip LangChain unless the pipeline gets complex.

> 💬 "If I started over, I'd begin with data curation and an eval set before writing any retrieval code, because data quality and measurement drove most of my problems. Then hybrid search with a reranker, and safety and citations from day one."

---

# Part 6 — Interview Q&A bank & STAR stories
*Cover the answers, read the question, answer aloud, then check.*

## A. Design choices
**Q1. Why RAG instead of fine-tuning or just prompting GPT?**
> 💬 "Plain GPT gives generic answers and can hallucinate. Fine-tuning is expensive, needs retraining for every content change, and can't cite sources. RAG keeps knowledge in a vector DB, so answers are grounded, updatable without retraining, and citable. The tradeoff is extra latency, and quality depends on retrieval."

**Q2. Why GPT-3.5 with temperature 0.7?** → Part 3.9. Cheap prototype choice; I'd lower it to 0.2.

**Q3. Which embedding model and vector DB, and what else did you consider?** → Parts 3.5 and 3.6. ada-002 + Chroma; alternatives Pinecone / pgvector, text-embedding-3-small.

**Q4. Why Flask / why LangChain?** → Part 2.2.

**Q5. Why put authority in the prompt instead of retrieval?** → Part 3.3. Retrieval-time weighting is better.

## B. Data & ingestion
**Q6. Where did the content come from? How did you clean and validate it?** → Parts 3.1 and 3.2.
> 💬 "About 60 PDFs and about 200 commentary pages. I cleaned the PDFs with PyMuPDF: repeated headers and footers, page numbers, short noise lines, whitespace. I tagged sources by authority. I didn't deduplicate formally, which I'd add with hashing, and I'd curate more tightly because some files were off-topic."

**Q7. Were you allowed to use those books and sites?**
> 💬 "It was an internal showcase prototype at Magic edtech, not a public product, so I used what I could access, but some PDFs are likely copyrighted. Before any public launch, I'd rebuild the corpus from public-domain texts, like Vivekananda and older Sutra translations, plus licensed content, and respect robots.txt and site terms when scraping."

**Q8. How did you chunk, and why that size?** → Part 3.4. 400 / 50; too big dilutes, too small loses context.

**Q9. Tokens vs words, does it matter?** → Part 3.4. Sanskrit uses more tokens; move to token-based, structure-aware chunking.

**Q10. What's the risk with scanned or Hindi PDFs?** → No text layer → OCR; Hindi → multilingual embeddings.

## C. Retrieval
**Q11. Walk me through one question end to end.** → Part 2.5.

**Q12. How did you retrieve? Top-k, metric, reranking, filters?** → Part 3.7.

**Q13. How do you handle Sanskrit terms and spelling variants?**
> 💬 "Embeddings handle rare Sanskrit words poorly and spellings vary. I'd use hybrid search, BM25 for exact terms plus vectors for meaning, merged with reciprocal rank fusion, plus diacritic normalization and a transliteration synonym map."

**Q14. A follow-up like "What is it good for?" What does your retriever search?** → Part 2.5. Query rewriting.

**Q15. Your "no context" branch, does it ever run?**
> 💬 "Almost never. The vector DB always returns the top k, even irrelevant ones. I'd add a similarity threshold, and if nothing passes, say it's outside my knowledge."

**Q16. What if sources contradict each other?** → Parts 3.3, 3.7 and 3.8. Diversity retriever + tradition labels + "present perspectives" prompt. A strength, so say it with confidence.

**Q17. How did you build the source-diversity retriever?** → Part 3.7.

**Q18. What's "lost in the middle"?** → Part 4.5.

## D. Hallucination & safety
**Q19. How did you stop it from making things up?**
> 💬 "The prompt grounds answers in the retrieved context with source labels, and I return the chunks for traceability. Honestly, I'd tighten it: answer only from context, cite sources, add a similarity threshold, lower the temperature, and say 'I don't know' for out-of-scope questions."

**Q20. How would you know whether it used the context or its own memory?** → Part 4.8. Citations + RAGAS faithfulness; test with facts only in your docs.

**Q21. Scraped content could contain hidden instructions. What's the risk?** → Part 4.6.

**Q22. A pregnant user asks about inversions. What happens?** → Part 5.2.

**Q23. How do you avoid bias toward one tradition?** → Part 3.3. Diversity retrieval, perspective prompting, context-dependent authority.

## E. Evaluation & testing
**Q24. How did you measure whether answers were good?** → Part 5.3. Be honest: manual review, then describe the plan.

**Q25. How did you test it?** → Part 5.4. No automated tests yet; describe the plan.

## F. Cost, scale & production
**Q26. What does one query cost and how would you cut it?** → Part 1.4 + Part 5.5. About $0.002–0.003; history is the hidden cost.

**Q27. You pass full history. What breaks after 50 messages?** → Part 3.10. Context overflow, cost, noise → sliding window + summary.

**Q28. If you switch embedding models?** → Part 3.5. Re-embed everything, version collections.

**Q29. How would you deploy it?** → Part 2.6.

**Q30. How do you secure it and protect user data?** → Part 2.7.

**Q31. What would you change to make it production-ready?** → Part 5.5.

## G. Big picture
**Q32. Would an agent help?** → Part 4.9.

**Q33. When would fine-tuning make sense?** → Part 4.1. Voice and format; combine with RAG.

**Q34. Is RAG dead with long-context models?** → Part 4.10.

**Q35. How would you support Hindi users?** → Multilingual embeddings / query translation; answer in the user's language.

**Q36. What's next for OmniYogi?** → Gap table top 4, then personalization (user profile: level, injuries, goals), routine-builder agent, pose images. To turn it from a prototype into a real product, the must-haves are a licensed corpus, health guardrails, an evaluation set with numbers, and deployment.

## H. Behavioral
**Q37. Did you build it alone? What was hardest?** → Part 1.3.

**Q37a. Why did you build this? Was it a company project or a side project?** → Part 1.3.
> 💬 "It was a showcase project at Magic edtech, and I presented it at our internal AI innovation showcase. The company encouraged engineers to build real projects on technologies they'd learned, for three reasons: we proved the skills hands-on, the company knew it already had people ready when clients asked for GenAI work, and strong projects could be integrated and funded. Mine stayed a prototype. I picked a RAG assistant for yoga because I wanted end-to-end GenAI experience in a domain I care about, and one with real difficulties: conflicting traditions, messy texts and health safety."

*Follow-up: "So it isn't in production?"* → "Right, it's a working local prototype with no real users yet. I have a clear list of what it would need before going live: health guardrails, an evaluation set, a licensed corpus and deployment."

**Q38. Hardest bug or surprise?** → STAR story 1 below.

**Q39. What would you do differently?** → Part 5.6.

**Q40. What did you learn?**
> 💬 "Three things. Data quality matters more than model choice. You have to measure retrieval separately from generation. And the hard parts of RAG are the edges: follow-ups, out-of-scope questions, conflicting sources and safety, not the happy path."

## STAR stories
**Story 1 — PDF noise (data quality)**
- **S:** The first version gave vague, off-target answers.
- **T:** Find out why.
- **A:** I inspected the retrieved chunks via the API and found headers, footers and page numbers polluting them. I wrote a PyMuPDF cleaner: header/footer detection, page-number regex, minimum line length, whitespace normalization.
- **R:** Chunks became real content and answers became noticeably more relevant. *Lesson: garbage in, garbage out.* (Follow-up insight: the filter was too aggressive for short sutras.)

**Story 2 — One book dominating (diversity)**
- **S:** Answers kept reflecting one author's view.
- **T:** Bring in multiple traditions.
- **A:** Found that the top-5 chunks often came from a single large book. Built a source-diversity retriever (over-fetch 2k, cap 2 per source) and a prompt that asks for multiple perspectives with tradition labels.
- **R:** Answers drew on several sources. *Lesson: relevance alone isn't enough; diversity matters for a domain with many schools.*

**Story 3 — Follow-up failure (conversational RAG)**
- **S:** Follow-up questions got generic answers.
- **T:** Find the cause.
- **A:** Traced it: the LLM saw the history but the retriever searched only the latest message ("What is it good for?").
- **R:** Designed query rewriting as the fix. *Lesson: memory for the LLM ≠ memory for retrieval.*

**Story 4 — The branch that never ran (self-critique)**
- **S:** I'd written a fallback for when no context is found.
- **T:** Check that off-topic questions are handled well.
- **A:** Realized Chroma always returns k results, so the fallback never triggers and irrelevant chunks get passed in.
- **R:** Designed a similarity threshold + "I don't know" path. *Lesson: test the failure paths, not just the happy path.*

---

# Part 7 — Cheat sheet & revision log

## 7.1 One-page cheat sheet
**Pipeline in one breath:** PDFs/web → PyMuPDF clean → 400/50 word chunks → ada-002 embeddings → ChromaDB → Flask retrieves top-5 → system prompt (persona + authority + perspectives) + history → GPT-3.5 → Postgres + React.

**Numbers:** ~60 PDFs · ~2M words · 218 web pages / 390 chunks · 400/50 · k = 5 (fetch 10, cap 2/source) · 1536-dim · temp 0.7 · auto-name after 5 msgs · ~$0.002–0.003/query · solo, ~3 months · Magic edtech showcase project · "Yoga Expert" on my resume.

**Why it exists:** Magic edtech showcase initiative → engineers proved new skills · company had ready, proven people for client GenAI work · strong projects could be integrated and funded. Presented at the internal AI innovation showcase. Status: stayed a prototype, never deployed or funded.

**Strengths to highlight:** source authority tagging · diversity retriever · multi-perspective prompt · PDF cleaner · full stack with sessions.

**Top gaps to own:** no threshold · follow-up retrieval · no health guardrails · no eval · diversity retriever not wired in.

**Glossary**
| Term | One line |
|---|---|
| RAG | Retrieve relevant documents, then generate an answer grounded in them |
| Embedding | A vector that represents meaning |
| Chunking / overlap | Splitting docs into pieces; overlap keeps boundary context |
| Vector DB / HNSW | Stores vectors; HNSW = fast approximate nearest-neighbour index |
| Cosine similarity | Similarity by the angle between vectors |
| Top-k | Number of chunks retrieved |
| Similarity threshold | Minimum score to accept a chunk |
| Hybrid search / BM25 / RRF | Keyword + vector search, merged by rank fusion |
| Reranker (cross-encoder) | Rescores query + chunk pairs more accurately |
| MMR | Relevance + diversity selection |
| Query rewriting | Turn a follow-up into a standalone question before retrieval |
| HyDE | Search using the embedding of a hypothetical answer |
| Grounding / faithfulness | Answer supported by the retrieved context |
| Lost in the middle | LLMs underuse the middle of long context |
| Prompt injection (indirect) | Malicious instructions hidden in retrieved content |
| Temperature | Randomness of generation |
| Context window | Max tokens per request |
| Semantic cache | Reuse answers for similar questions |
| RAGAS | RAG eval metrics: faithfulness, relevancy, context precision/recall |
| LLM-as-judge | A model grades answers against a rubric |
| Guardrails | Input/output checks for safety and scope |
| Agent / tool calling | An LLM that plans and calls tools in a loop |
| GraphRAG | Retrieval over a knowledge graph of entities and relations |
| pgvector | Vector search inside PostgreSQL |

**Top 5 most likely questions:** (1) Walk me through one query end to end. (2) Why RAG? (3) Chunking choice. (4) How do you prevent hallucination? (5) How did you evaluate it? *Bonus differentiator:* health safety.

## 7.2 Revision log
| Date | Project change | Doc update |
|---|---|---|
| 2026-12-18 | — (current state documented) | First version created |
| 2026-12-18 | — | Added project motivation (Magic edtech showcase initiative) to 1.1, 1.3, Q7, Q36, new Q37a and the cheat sheet |
| 2026-12-20 | — | Matched to resume: "Yoga Expert" name, showcase presentation, past tense (left the company April 2026; never integrated or funded) |
| | | |
