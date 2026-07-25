# Forward Deployed AI Engineer Mastery Plan

**Level (verified):** Self-reported Intermediate; placement quiz corrected this to Intermediate on client-facing scoping, but early-dabbled on LLM/RAG engineering and full-stack prototyping (couldn't reason through RAG-vs-fine-tuning cleanly, no working architecture for a live agent demo). Plan is built from the corrected baseline.
**Goal:** Land an FDE job paying $150K+.
**Track:** Career switch (from BI Developer).
**Length:** 90 days (Integrated FDE track + Career-switch goal + mixed beginner/intermediate placement = longest plan per the scaling rules).
**Daily budget:** 60–90 min for Learn/Test; several Do cells (deploys, capstone builds) will run longer — treat those as project time, not a violation of the plan.

**Assumptions stated up front:**
- You already have professional SQL/BI experience; this plan does not re-teach SQL fundamentals, only how to wrap them in an agent.
- "Integrated FDE track" was your explicit choice over specializing in just one of the three FDE sub-skills.
- The $150K+ FDE target is **not** the Day-90 outcome. Market data (July 2026 search) shows most FDE postings ask for 2–5+ years of engineering experience, and true entry-level FDE roles are rare. This plan targets a realistic **first rung**: an "AI implementation engineer" / "solutions engineer" role at a smaller AI company, roughly $90K–$140K, by Day 90. The $150K+ FDE-proper target is realistically a Month 6–9 outcome, built on top of the real client-facing AI deployment experience you'll have gained by then.

---

## Milestone ladder

- **Week 1:** Personal "prompting cheat sheet" + a ticket-classifier prompt that correctly handles 5 adversarial test cases.
- **Week 2:** Working local retrieval script (query → top-3 relevant chunks) + a FastAPI app with working GET/POST/DB endpoints.
- **Week 3:** FastAPI backend deployed to a public URL + your first written client-scoping case study.
- **Week 4:** Demo #1 — a RAG app with a Streamlit UI — live at a public URL, with a plain-English architecture README.
- **Week 5 (Day 30 checkpoint):** Working text-to-SQL agent answering 5/5 test questions, with a human-approval safety gate.
- **Week 6:** Demo #2 — deployed text-to-SQL agent with a Streamlit front end — live at a public URL.
- **Week 7:** Written RAG-triad evaluation report scoring 10+ real answers on context relevance, groundedness, and answer relevance.
- **Week 8:** Demo #3 (capstone "Ask Your Data" app) deployed, correctly routing 8/10 mixed questions to the right backend.
- **Week 9 (Day 60 checkpoint):** Public portfolio page live linking all 3 demos + case studies; 10+ job applications submitted.
- **Week 10:** Recorded, under-90-second pitches for all 3 demos; 25+ applications submitted.
- **Week 11:** Weakest-area re-quiz passed at 80+; capstone shipped with one new meaningful feature.
- **Week 12:** One completed full mock interview loop (technical + case-study + behavioral); 45+ applications submitted.
- **Week 13 (Day 90 checkpoint):** Portfolio dossier PDF assembled + Day-90 retrospective with a stated Month 4–9 roadmap toward the $150K+ target.

---

## Free resources used in this plan (all verified live, July 2026)

- [Anthropic's Interactive Prompt Engineering Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) — 9 chapters + appendix, GitHub/Jupyter.
- [DeepLearning.AI: Retrieval Augmented Generation (RAG)](https://www.deeplearning.ai/courses/retrieval-augmented-generation) — 5-module course, free during platform beta.
- [DeepLearning.AI: AI Agents in LangGraph](https://www.deeplearning.ai/courses/ai-agents-in-langgraph) — 9 lessons, free during platform beta.
- [DeepLearning.AI: Building and Evaluating Advanced RAG](https://www.deeplearning.ai/courses/building-evaluating-advanced-rag) — 6 lessons, free during platform beta.
- [FastAPI Tutorial — User Guide](https://fastapi.tiangolo.com/tutorial/) — official docs, always free.
- [Streamlit: Get Started](https://docs.streamlit.io/get-started) and [30 Days of Streamlit](https://30days.streamlit.app/) — official docs + free challenge.
- [Render: Deploy a FastAPI App](https://render.com/docs/deploy-fastapi) — official free-tier deployment docs.
- [Getting Started with AI: Text-to-SQL with LangChain](https://gettingstarted.ai/blog/tutorial-on-how-to-convert-natural-language-text-to-sql-using-langchain/) — free tutorial.
- [Coursera (University of Alberta): Client Needs and Software Requirements](https://www.coursera.org/learn/client-needs-and-software-requirements) — free to enroll/audit.
- [Coursera (Microsoft): Requirements Gathering in Business Analysis](https://www.coursera.org/learn/requirements-gathering-in-business-analysis) — free to enroll/audit.
- [freeCodeCamp: Full Stack Developer Curriculum](https://www.freecodecamp.org/learn/full-stack-developer-v9) — backup/reference if you need deeper HTML/JS/DB fundamentals.

---

## Day-by-day

### Week 1 — Prompting foundations + requirements basics + first API

| Day | Topic | Learn | Do | Test (tomorrow covers) |
|---|---|---|---|---|
| 1 | Prompt structure & roles | [Prompt Eng Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) Ch.1–3, 45 min | Rewrite 3 real prompts you've used with agents at work, applying clarity + role-assignment. Save before/after. | Ch.1-3 + why clarity failures happen |
| 2 | Data vs. instructions | Ch.4–5, 45 min | Build an XML-tagged prompt template that classifies support tickets by urgency. | Ch.4-5 + RAG-vs-fine-tuning distinction (your placement-quiz gap) |
| 3 | Chain-of-thought & examples | Ch.6–7, 45 min | Add step-by-step reasoning + 3 few-shot examples to yesterday's classifier; test on 5 tickets. | Ch.6-7 + chain-of-thought check |
| 4 | FastAPI basics | [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/) — First Steps, Path/Query Params, 60 min | Install FastAPI; build "hello world" + one GET endpoint with a query param returning mock ticket data. | Path ops, decorators, dev server |
| 5 | Requirements fundamentals | [Client Needs & Software Requirements](https://www.coursera.org/learn/client-needs-and-software-requirements) Module 1, 60 min | Write a 1-page requirements brief for "AI handles customer support," with 3 clarifying questions (improve on your placement-quiz answer). | Requirement types + scope control |
| 6 | Avoiding hallucinations | Ch.8 + Appendix (Tool Use intro), 45 min | Stress-test your classifier with 5 adversarial inputs designed to cause a wrong/hallucinated category; log failures. | Hallucination mitigation + tool-use basics |
| 7 | Weekly review | Re-read your own Day 1-6 notes, 30 min | Consolidate into a 1-page prompting cheat sheet; re-run missed questions from this week. | **Practical assessment** — rubric: (1) cheat sheet covers all 6 techniques, (2) classifier handles all 5 adversarial cases, (3) requirements brief has 3+ specific questions |

### Week 2 — RAG fundamentals I + FastAPI deeper + client interaction

| Day | Topic | Learn | Do | Test |
|---|---|---|---|---|
| 8 | RAG pipeline overview | [DLAI: RAG](https://www.deeplearning.ai/courses/retrieval-augmented-generation) Module 1, 60 min | Diagram the RAG pipeline from memory, then check against the course diagram. | RAG stages + RAG vs. fine-tuning (redo your placement question cold) |
| 9 | Search foundations | RAG course Module 2, 60 min | Implement basic keyword search over 10 sample docs in raw Python (no library) to feel why semantic search matters. | Keyword vs. semantic vs. hybrid search |
| 10 | Request bodies & validation | [FastAPI](https://fastapi.tiangolo.com/tutorial/) — Request Body, Query Validations, 60 min | Add a POST endpoint accepting a JSON ticket body, validated with Pydantic. | Request bodies + Pydantic |
| 11 | Vector databases | RAG course Module 3, 60 min | Chunk + embed 10 of your own documents; store in a local vector store. | Chunking strategies + vector DB basics |
| 12 | SQL databases in FastAPI | FastAPI — SQL (Relational) Databases, 60 min | Connect FastAPI to local SQLite/Postgres; add a GET endpoint that queries it. | SQLAlchemy + DB dependency injection |
| 13 | Client interaction | [Client Needs & Software Requirements](https://www.coursera.org/learn/client-needs-and-software-requirements) Module 2, 60 min | Draft 5 "good questions to ask your client" for "we want AI in our workflow"; role-play answering them yourself. | Client-interaction techniques + wireframes |
| 14 | Weekly review | — | Combine Day 9/11 work into one retrieval script: query in, top-3 chunks out. | **Practical assessment** — rubric: (1) retrieval script returns relevant chunks for 3 test queries, (2) FastAPI app has working GET+POST+DB, (3) can explain chunking tradeoffs in under 2 min |

### Week 3 — RAG fundamentals II + Streamlit + first scoping doc

| Day | Topic | Learn | Do | Test |
|---|---|---|---|---|
| 15 | Generation with retrieved context | RAG course Module 4, 60 min | Wire your retrieval script to an LLM call: pass top-3 chunks as context, generate an answer. | Prompt augmentation with context |
| 16 | Production RAG concerns | RAG course Module 5, 60 min | Add logging (query, chunks, answer) to your script; identify one production risk. | Latency/cost/staleness concerns |
| 17 | Streamlit basics | [Streamlit: Get Started](https://docs.streamlit.io/get-started), 60 min | Build a one-page Streamlit UI: text box + submit button calling your RAG script. | Streamlit widgets + app structure |
| 18 | Streamlit layout | Streamlit First Steps tutorial, 45 min | Add a sidebar showing retrieved source chunks (transparency = real FDE demo requirement). | Sidebar, columns, caching |
| 19 | Writing requirements | [Client Needs & Software Requirements](https://www.coursera.org/learn/client-needs-and-software-requirements) Module 3, 60 min | Write your first full client-scoping case study: user stories + acceptance criteria for "AI chat over our internal docs." | User stories + acceptance criteria |
| 20 | Deployment basics | [Render: Deploy a FastAPI App](https://render.com/docs/deploy-fastapi), 45 min | Deploy your FastAPI backend (free tier); confirm it's reachable publicly. | Deployment steps + service types |
| 21 | Weekly review (Milestone 3) | — | Connect your Streamlit app to the deployed backend instead of running locally. | **Practical assessment** — rubric: (1) RAG app answers 3 test questions with cited sources, (2) backend live publicly, (3) scoping doc has testable acceptance criteria |

### Week 4 — Agent fundamentals + Demo #1 shipped

| Day | Topic | Learn | Do | Test |
|---|---|---|---|---|
| 22 | Agent from scratch | [DLAI: AI Agents in LangGraph](https://www.deeplearning.ai/courses/ai-agents-in-langgraph) — Intro + Build an Agent from Scratch, 60 min | Build the from-scratch agent alongside the video, in your own environment. | Agent loop: decide → act → observe |
| 23 | LangGraph components | LangGraph course — Components, 60 min | Rebuild yesterday's agent using LangGraph's graph structure. | Nodes, edges, state |
| 24 | Tool use | LangGraph course — Agentic Search Tools, 45 min | Add a real tool (search or custom function) to your agent; test on 3 queries. | Tool/function-calling mechanics |
| 25 | Persistence | LangGraph course — Persistence and Streaming, 60 min | Add persistence so your agent remembers state across a multi-turn conversation. | Threads, state reload |
| 26 | Human-in-the-loop | LangGraph course — Human in the Loop, 45 min | Add a human-approval checkpoint before a risky agent action. | Why FDE demos need approval gates for trust |
| 27 | Wrap-up | LangGraph course — Essay Writer + Conclusion, 45 min | Polish Demo #1's UI; write a plain-English architecture README. | Full LangGraph course quiz |
| 28 | Milestone: Demo #1 live | — | Final QA: test 10 realistic questions, fix breaks, confirm the URL works from another device. | **Practical assessment** — rubric: (1) 8/10 test questions correct, (2) README is clear to a non-technical reader, (3) can sketch RAG architecture from memory in under 5 min (recheck your Q1 placement gap) |

### Week 5 — Day 30 milestone + text-to-SQL agent begins

| Day | Topic | Learn | Do | Test |
|---|---|---|---|---|
| 29 | Guardrails | Review Day 6 notes + Ch.9 (Complex Prompts), 45 min | Add guardrails so your RAG app says "I don't know" instead of hallucinating on out-of-scope questions. | Guardrail patterns for production LLM apps |
| 30 | **MILESTONE — Day 30 checkpoint** | — | Publish Demo #1's URL + a short screen-recording walkthrough (under 2 min). Update the progress tracker: Weeks 1-4 milestones complete. | None — milestone review day |
| 31 | Text-to-SQL setup | [Text-to-SQL with LangChain](https://gettingstarted.ai/blog/tutorial-on-how-to-convert-natural-language-text-to-sql-using-langchain/), 60 min | Set up a local SQL DB with realistic BI-style tables (sales/customers/orders, or a public sample dataset). | SQL agent architecture: question → SQL → execute → answer |
| 32 | Text-to-SQL chain | Same tutorial, continued, 60 min | Get a working text-to-SQL chain answering 5 natural-language questions (this directly answers your Q2 placement gap). | Query generation vs. execution — why the distinction matters for safety |
| 33 | Agent-wrapping the SQL chain | Revisit LangGraph — Tools + Human in the Loop, 45 min | Wrap the text-to-SQL chain as a LangGraph tool with human approval before any non-SELECT query. | SQL injection risk + approval gates |
| 34 | Error handling | FastAPI — Handling Errors, 45 min | Expose the text-to-SQL agent as a FastAPI endpoint with error handling for malformed questions. | Error-handling patterns |
| 35 | Weekly review | — | Sketch the full "ops team queries Postgres in plain English" architecture (your exact Q2 placement question) from memory; compare to Day 0. | **Practical assessment** — rubric: (1) agent answers 5/5 test questions, (2) approval gate blocks at least one unsafe query, (3) sketch names agent, LLM, SQL execution layer, guardrail, API, frontend |

### Week 6 — Text-to-SQL agent → Demo #2

| Day | Topic | Learn | Do | Test |
|---|---|---|---|---|
| 36 | Streamlit data display | [Streamlit docs](https://docs.streamlit.io/get-started) — data/widgets, 45 min | Build a front end: text input, results table, expandable "show me the SQL" section. | st.dataframe, st.expander |
| 37 | Charts & caching | [30 Days of Streamlit](https://30days.streamlit.app/) — 2 relevant days, 45 min | Add a chart when the query result is numeric. | st.cache_data + why it matters for demo responsiveness |
| 38 | CORS & service split | FastAPI — Middleware, CORS, 45 min | Connect the Streamlit front end to the FastAPI backend as separate services (the real FDE pattern). | CORS + why client deployments need it |
| 39 | Quality requirements | [Client Needs & Software Requirements](https://www.coursera.org/learn/client-needs-and-software-requirements) Module 4, 60 min | Write acceptance criteria for the SQL agent as if scoping it for a real client — what's "done," what's out of scope for v1. | Resolving ambiguous requirements |
| 40 | Production recall | Review RAG course Module 5 notes, 30 min | Add a "confidence" indicator flagging risky queries (e.g., ones touching many tables). | Spaced-repetition: production RAG/agent risk factors |
| 41 | Multi-service deploy | [Render docs](https://render.com/docs/deploy-fastapi), 45 min | Deploy the FastAPI backend to Render, the Streamlit front end to Streamlit Community Cloud. | Multi-service deployment basics |
| 42 | Milestone: Demo #2 live | — | Full QA: 8 realistic ops-team questions against the deployed system. | **Practical assessment** — rubric: (1) 6/8 correct, (2) guardrail still works deployed, (3) can explain the frontend/backend split and why it matters for clients |

### Week 7 — Evals + reliability

| Day | Topic | Learn | Do | Test |
|---|---|---|---|---|
| 43 | Advanced retrieval | [DLAI: Building & Evaluating Advanced RAG](https://www.deeplearning.ai/courses/building-evaluating-advanced-rag) — Pipeline, 45 min | Identify one retrieval weakness in Demo #1 (e.g., context split across chunk boundaries). | Sentence-window / auto-merging concepts |
| 44 | The RAG triad | Same course — RAG Triad of Metrics, 60 min | Manually score 10 of Demo #1's past answers on the RAG triad, by eye. | Define context relevance, groundedness, answer relevance from memory (core FDE interview topic) |
| 45 | Sentence-window retrieval | Same course, 45 min | Implement sentence-window retrieval; compare 5 answers before/after. | Sentence-window vs. baseline tradeoffs |
| 46 | Auto-merging retrieval | Same course, 45 min | Try auto-merging retrieval on the same 5 questions, or write up when you'd choose each method. | When each retrieval method wins |
| 47 | Citation grounding (+ monetization) | Prompt Eng Appendix — Chaining, Search & Retrieval, 45 min | Add "cite your source chunk" to the RAG prompt; verify citations match content. Then post a short LinkedIn update about what you learned — starts building your public track record early. | Prompt chaining patterns |
| 48 | Evaluation report (monetization day) | — | Write and publish a 1-page evaluation report for Demo #1: RAG-triad scores, what improved, what's still weak — a real interview work sample. | None |
| 49 | Weekly review | — | Update both demos' READMEs with your evaluation methodology. | **Practical assessment** — rubric: (1) report scores 10+ answers on all 3 dimensions, (2) at least one retrieval improvement measured, (3) can explain groundedness vs. answer relevance without notes |

### Week 8 — Capstone scoping + monetization thread begins

| Day | Topic | Learn | Do | Test |
|---|---|---|---|---|
| 50 | Capstone scoping | Review Week 3 case study, 30 min | Draft the scoping doc for Demo #3, "Ask Your Data" — plain-English Q&A over both structured DB and unstructured docs. Write it as a real client pitch. | None |
| 51 | Market scan (monetization day) | Skim 3-5 real FDE-adjacent job postings, 45 min | Build a target list of 20 startups hiring "AI implementation engineer" / "solutions engineer" titles. | None |
| 52 | Multi-file FastAPI | FastAPI — Bigger Applications, 45 min | Restructure the capstone backend into routers (RAG router, SQL-agent router). | Project structure at scale |
| 53 | Resume/profile (monetization day) | — | Rewrite resume/LinkedIn headline + summary leading with your 2 shipped demos and BI-to-AI story. | None |
| 54 | Capstone backend build | — | Build the unified backend: one router deciding RAG vs. SQL-agent per question. | None (heavy build day) |
| 55 | Capstone frontend build | — | Build the Streamlit chat interface: routes to the right backend, shows sources or SQL as appropriate. | None (heavy build day) |
| 56 | Weekly review | — | Deploy the capstone; QA with 10 mixed questions. | **Practical assessment** — rubric: (1) 8/10 correctly routed, (2) scoping doc reads like a real deliverable, (3) target list has 20 named companies + titles |

### Week 9 — Capstone polish + first applications

| Day | Topic | Learn | Do | Test |
|---|---|---|---|---|
| 57 | Bug fixing | — | Fix the 2 worst failure cases from Day 56's QA. | None |
| 58 | Applications (monetization day) | — | Apply to 5 companies from your target list, tailoring bullets to each posting. | None |
| 59 | API testing | FastAPI — Testing, 45 min | Write 5 automated tests for the capstone's endpoints. | Basic API testing concepts |
| 60 | **MILESTONE — Day 60 checkpoint** | — | Publish all 3 demos + case studies on one portfolio page; share the link. Update progress tracker: 3 portfolio pieces done, applications started. | None — milestone review |
| 61 | Applications + outreach (monetization day) | — | Apply to 5 more companies; personalize outreach to 3 people at target companies referencing your capstone. | None |
| 62 | Architecture write-up | — | Write a 1-page "architecture decisions" doc: what you'd change for a client with 10x the data. | None (also interview-prep material) |
| 63 | Weekly review | — | — | **Practical assessment** — rubric: (1) portfolio live, all 3 links work, (2) 10+ applications submitted, (3) architecture doc shows real cost/latency/accuracy tradeoff thinking |

### Week 10 — Interview prep begins

| Day | Topic | Learn | Do | Test |
|---|---|---|---|---|
| 64 | Interview formats | Review common FDE interview formats, 45 min | Time yourself: sketch an architecture for a new hypothetical client ask in 10 minutes, recorded, out loud. | None |
| 65 | Applications (monetization day) | — | Apply to 5 more companies; follow up on Week 9 outreach. | None |
| 66 | Mock case-study round | — | Given a vague ask ("help our sales team with AI"), write scoping questions + a v1 architecture in 30 minutes. | None |
| 67 | Critique & revise | — | Review Day 66 critically; rewrite your weakest section. | Spaced-repetition: 2-week-mark re-quiz on Weeks 1-2 + Weeks 5-6 missed items |
| 68 | Applications + informational interviews (monetization day) | — | Apply to 5 more companies (25 total); request 2 informational interviews on LinkedIn. | None |
| 69 | Pitch practice | — | Practice explaining each demo in under 90 seconds, as if to a non-technical client. Record and review. | None |
| 70 | Weekly review | — | — | **Practical assessment** — rubric: (1) can sketch a new architecture from a vague ask in 10 min, (2) 25+ total applications, (3) all 3 pitches under 90 sec and jargon-free |

### Week 11 — Deepen weak spots + continued search

| Day | Topic | Learn | Do | Test |
|---|---|---|---|---|
| 71 | Targeted re-study | Identify your single weakest area from the missed-question pool | Spend the day re-studying only that area. | Targeted re-quiz on that weak area |
| 72 | Applications (monetization day) | — | Apply to 5 more companies; follow up on responses so far. | None |
| 73 | Capstone feature | — | Add one meaningful feature an interviewer would ask about (auth, rate limiting, or a second data source). | None |
| 74 | Mock technical grill | — | Have someone (or yourself, recorded) grill you on "RAG vs. fine-tuning" and "how would you scale this 10x" for your capstone. | None |
| 75 | Applications (monetization day) | — | Apply to 5 more companies (35+ total); respond to informational-interview replies. | None |
| 76 | Docs update | — | Update your architecture-decisions doc and resume with Day 73's new feature. | Spaced-repetition: 7-day-mark re-quiz on Weeks 8-9 missed items |
| 77 | Weekly review | — | — | **Practical assessment** — rubric: (1) weakest-area re-quiz scores 80+, (2) new capstone feature live, (3) 35+ total applications |

### Week 12 — Interview loops

| Day | Topic | Learn | Do | Test |
|---|---|---|---|---|
| 78 | Company-specific prep | — | Prep for any scheduled interviews (company product, likely FDE use cases). If none yet: 5 more applications + 2 more informational-interview requests. | None |
| 79 | Mock live-coding | — | Build a small feature (new LangGraph tool) with a 45-min timer, thinking out loud. | None |
| 80 | Applications + follow-ups (monetization day) | — | Apply to 5 more companies; politely follow up on all non-responsive applications from Weeks 8-11. | None |
| 81 | Portfolio polish | — | Tighten your portfolio page and READMEs — assume a hiring manager has 90 seconds. | None |
| 82 | Full mock interview loop | — | Run a full loop — technical + case-study + behavioral — even if self-run, end to end. | Spaced-repetition: clear remaining missed-question pool |
| 83 | Applications (monetization day) | — | Apply to 5 more companies (45+ total). | None |
| 84 | Weekly review | — | — | **Practical assessment** — rubric: (1) completed one full mock loop, (2) portfolio/READMEs interview-ready, (3) 45+ total applications with some responses in motion |

### Week 13 — Final push (Days 85-90)

| Day | Topic | Learn | Do | Test |
|---|---|---|---|---|
| 85 | Interview prep / applications | — | Prep for any live interviews; regardless, submit 5 more applications and 2 outreach follow-ups. | None |
| 86 | Progress check | — | Revisit your Day 0 placement-quiz answers (RAG vs. fine-tuning, text-to-SQL architecture, client scoping) and write how you'd answer each now. | Full recall check on all 3 original placement questions |
| 87 | Applications + outreach (monetization day) | — | Apply to 5 more companies; send 3 personalized outreach messages referencing specifics about each company's product. | None |
| 88 | Interview finalization / pattern audit | — | If interviewing: final prep + negotiation-prep reading (know your number, know your walk-away). Also audit 45 days of applications for response patterns and adjust your target list. | None |
| 89 | Portfolio dossier | — | Consolidate demos, case studies, architecture docs, and evaluation reports into a single portfolio-dossier PDF. | None |
| 90 | **MILESTONE — Day 90 checkpoint** | — | Final review against the Day-90 goal: land or reach late-stage interviews for a $90-140K AI-implementation-engineer/solutions-engineer role. Update the tracker with a full retrospective and your Month 4-9 roadmap toward $150K+ FDE roles. | **Final comprehensive assessment** — rubric: (1) 3 polished, deployed demos with case studies, (2) 45+ applications with an active interview pipeline, (3) can articulate the Month 6-9 path to $150K+ FDE roles based on real experience gained |
