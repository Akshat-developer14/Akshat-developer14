# Hi, I'm Akshat Sharma 👋

### Backend & Full-Stack Software Engineer | Java, Next.js & Applied AI

BCA graduate (9.49 CGPA, Chitkara University) focused on building reliable backend APIs, multi-tenant web applications, and practical LLM-powered workflows. I care about clean layered architecture, measurable performance, and shipping tested, production-ready code.

📍 Rajpura, Punjab, India *(Open to Relocation / Remote)*  
🌐 [akshatsharma.space](https://akshatsharma.space) | 💼 [LinkedIn](https://linkedin.com/in/akshat-sharma-01b409275) | 📫 [akshatsharma14@zohomail.in](mailto:akshatsharma14@zohomail.in)

---

### Core Technical Stack

- **Languages:** Java, SQL, TypeScript, JavaScript, Python
- **Backend & APIs:** Spring Boot, Spring Security, Spring Data JPA, Hibernate, RESTful APIs, FastAPI, Stateless JWT Auth
- **Frontend:** Next.js, React.js, Tailwind CSS
- **Database & Caching:** PostgreSQL (Supabase / Neon), Redis (Upstash), HikariCP Connection Pooling
- **AI & LLM Systems:** LangGraph, LangChain, FAISS, Groq API, Tavily Search, Prompt Engineering, Structured JSON Outputs
- **Testing, DevOps & Workflow:** JUnit 5, Mockito, Spring MockMvc, Grafana k6, Docker, Git, GitHub, Gradle, Maven, Postman, Render, Vercel

---

### Featured Projects

#### [SwiftRoute — URL Shortener & Analytics Backend](https://github.com/Akshat-developer14/swiftroute)
**Stack:** Java · Spring Boot · PostgreSQL (Supabase) · Redis (Upstash) · Docker · JUnit 5 · Mockito · Grafana k6 · Gradle
- Built a layered REST API with collision-safe Base62 short codes, custom aliases, stateless dual-token JWT `HttpOnly` cookie authentication, and Swagger/OpenAPI documentation; containerized with Docker and deployed on Render.
- Implemented cache-aside and write-through Redis caching with TTL expiration, `@Async` click logging, and HikariCP pool tuning to remove synchronous PostgreSQL reads and click writes from the `302` redirect path.
- Benchmarked with Grafana k6 (25 VUs, 70s, local JAR + cloud Supabase/Upstash), cutting p95 latency by **93.3%** (`760.19 ms` → `50.65 ms` vs. uncached DB), lifting throughput **3.61x** (`107.90 req/s`), with **0 collisions** across 500 concurrent writes.
- Added automated unit and controller slice tests across 11 classes using JUnit 5, Mockito, and Spring MockMvc (`@WebMvcTest`).
- 🔗 [Live API Docs](https://swiftroute.akshatsharma.space/swagger-ui/index.html) | 📂 [Source](https://github.com/Akshat-developer14/swiftroute)

#### [OpticMark — Multi-Tenant Smart Attendance SaaS](https://opticmark.xyz)
**Stack:** Next.js · TypeScript · PostgreSQL (Neon) · Custom JWT Auth · Vercel
- Engineered a zero-hardware, multi-tenant attendance SaaS running on serverless infrastructure with organization-level data isolation and RBAC.
- Built a multi-factor check-in pipeline combining 30-second rotating QR codes (100s link expiry), 5-minute session PINs, campus-radius geolocation checks, and in-browser facial vector extraction with server-side matching.
- Designed normalized, organization-scoped PostgreSQL schemas with connection pooling for serverless concurrency, paired with custom route-protection middleware and stateless JWT auth built without third-party libraries (e.g., NextAuth).
- 🔗 [Live App](https://opticmark.xyz) | 📂 [Source](https://github.com/Akshat-developer14/opticmark-web)

#### [Dual-Source Agentic RAG Assistant](https://github.com/Akshat-developer14/dual-source-agentic-rag-assistant)
**Stack:** Python · LangGraph · LangChain · FAISS · Groq API · Tavily Search
- Architected a cyclical LangGraph RAG pipeline over AWS Well-Architected documentation using Groq-hosted LLMs, pairing query contextualization with a 4-way JSON router to deflect off-topic queries before retrieval.
- Indexed PDF documentation in a local FAISS store with a self-corrective grader that dynamically tunes `k` (`4–10`), rewrites queries from gap notes, and falls back to Tavily web search when local context is insufficient.
- Implemented citation-grounded JSON synthesis and an automated LLM-as-a-Judge evaluation harness (7 curated test cases) validating routing accuracy, groundedness, and strict source attribution.
- 📂 [Source](https://github.com/Akshat-developer14/dual-source-agentic-rag-assistant)

---

### Additional ML & NLP Projects

- **[Urban Traffic Flow Prediction & Anomaly Dashboard](https://github.com/Akshat-developer14/traffic-flow-analysis)** — Python, Scikit-Learn, XGBoost · Traffic volume forecasting (R² = 0.955), congestion classification (92% accuracy), and anomaly detection with a centralized leakage-free preprocessing pipeline. ([Live Demo](https://traffic-flow-analysis.streamlit.app/) | [Source](https://github.com/Akshat-developer14/traffic-flow-analysis))
- **[Customer Intent Router: Attention Bi-LSTM vs. DistilBERT](https://github.com/Akshat-developer14/attention-bilstm-intent-router)** — PyTorch, ONNX Runtime, DistilBERT · Exported a custom Bi-LSTM with self-attention to ONNX, cutting CPU inference latency by **4.3x** (`16.89 ms` vs. `73.52 ms`, `1.19 MB` footprint) with >90% accuracy across 27 intents. ([Source](https://github.com/Akshat-developer14/attention-bilstm-intent-router))
- **[Customer Churn Financial Analytics Pipeline](https://github.com/Akshat-developer14/Customer-Churn-Financial-Analysis)** — Python, CatBoost, Optuna, Scikit-Learn · Dual-domain churn classification tuned over 30 Optuna trials (Banking: 81.0%, Telecom: 77.0%). ([Source](https://github.com/Akshat-developer14/Customer-Churn-Financial-Analysis))

---

### Engineering Principles

- **Architecture Over Boilerplate:** Clean separation of concerns, strict tenant/role guards, caching and connection pooling where they matter, and containerized setups.
- **Pragmatic AI-Assisted Workflows:** I use AI coding tools as a co-developer for faster scaffolding, debugging, and refactoring—backed by explicit constraints, manual diff review, and automated tests.
- **Verified Decisions:** Benchmark assumptions with real load/evaluation metrics instead of guessing.