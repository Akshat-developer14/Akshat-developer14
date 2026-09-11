# Hi there, I'm Akshat Sharma 👋

### Full-Stack & Machine Learning Engineer | GenAI & Next.js Systems

I architect production-grade machine learning pipelines, agentic GenAI backends (LangGraph, FastAPI), and scalable full-stack web platforms (Next.js). My engineering focus centers on leakage-free statistical modeling, low-latency edge inference, and secure, cost-optimized deployment architectures.

📫 **Email:** [akshat.dev.tech@gmail.com](mailto:akshat.dev.tech@gmail.com) | 💼 **LinkedIn:** [linkedin.com/in/akshat-sharma-01b409275](https://linkedin.com/in/akshat-sharma-01b409275)

---

### 💼 What I Build (Freelance & Contract)
* **Production Web & SaaS Applications:** Complete Next.js & PostgreSQL platforms with edge authentication, RBAC, and zero-hardware verification.
* **Autonomous GenAI & Agentic Pipelines:** Multi-node cyclical LangGraph workflows, corrective RAG (CRAG), and fast streaming APIs with FastAPI.
* **Predictive ML & Analytics Dashboards:** Leakage-proof regression/classification pipelines (XGBoost, CatBoost, Optuna) deployed directly as interactive Streamlit apps.

---

### 🚀 Core Technical Stack

* **Full-Stack & Cloud:** Next.js (App Router), TypeScript, JavaScript, Tailwind CSS, Vercel Serverless, Docker
* **Backend & Systems:** FastAPI, PostgreSQL (Neon/Supabase), Redis (Session TTL/Caching), SQLAlchemy, REST APIs, JWT Auth
* **Generative AI & Agents:** LangGraph, LangChain, Corrective RAG (CRAG), Groq API, FAISS, Tavily Search, Prompt Engineering
* **Machine Learning & NLP:** PyTorch, Scikit-Learn, XGBoost, CatBoost, Optuna, ONNX Runtime, Transformers, Pandas, NumPy

---

### 🏆 Featured Production Projects

#### 🌐 [OpticMark — Production Zero-Hardware Attendance SaaS](https://opticmark.xyz)
* **Tech:** Next.js, PostgreSQL (Neon Serverless), Edge Middleware, Vercel, Resend, Stripe
* **Production Architecture:** Deployed full-stack SaaS eliminating biometric hardware by running edge-based facial verification directly inside student mobile browsers using 128-dimensional encodings.
* **Anti-Proxy Security:** Built a multi-factor anti-spoofing loop combining dynamic 30-second rotating cryptographic QR codes, active PINs, and GPS geofencing.
* **Multi-Tenant System:** Engineered custom stateless JWT authentication and granular role-based access control (RBAC) across 4 permission tiers.
* 🔗 **Live URL:** [opticmark.xyz](https://opticmark.xyz) | 📂 **Source:** [github.com/Akshat-developer14/opticmark-web](https://github.com/Akshat-developer14/opticmark-web)

#### 🤖 [Adaptive Multi-Source Agentic Assistant (AWS Architecture)](https://github.com/Akshat-developer14/dual-source-agentic-rag-assistant)
* **Tech:** LangGraph, FastAPI, Supabase PostgreSQL, Groq API, Tavily Search, Next.js 15
* **Agentic Routing:** Multi-node cyclical LangGraph workflow executing dynamic query rewriting, multi-path intent routing, and zero-token short-circuiting for chitchat.
* **Autonomous Fallback & Cost Optimization:** Evaluates initial context density via a dedicated grader node before triggering Tavily web search. Uses tiered model routing (lightweight 20B models for routing/grading, 120B model for final synthesis).
* **Streaming Engine:** Delivers real-time token streaming via FastAPI Server-Sent Events (SSE) with session state persistence.
* 📂 **Source:** [github.com/Akshat-developer14/dual-source-agentic-rag-assistant](https://github.com/Akshat-developer14/dual-source-agentic-rag-assistant)

#### 📊 [Predictive Urban Traffic Volume Dashboard](https://github.com/Akshat-developer14/traffic-flow-analysis)
* **Tech:** Python, XGBoost, Scikit-Learn, Streamlit Cloud, uv
* **Modeling & Metrics:** Engineered a multi-model regression pipeline achieving an $R^2$ of 0.955 on temporal traffic datasets.
* **Leakage-Proof Pipeline:** Strict feature separation using Scikit-Learn `Pipeline` and `ColumnTransformer` modules with cyclical sine/cosine temporal transformations.
* 🔗 **Live Demo:** [traffic-flow-analysis.streamlit.app](https://github.com/Akshat-developer14/traffic-flow-analysis) *(Update with your direct Streamlit link)* | 📂 **Source:** [github.com/Akshat-developer14/traffic-flow-analysis](https://github.com/Akshat-developer14/traffic-flow-analysis)

#### ⚡ [Customer Intent Router: Attention Bi-LSTM vs. DistilBERT](https://github.com/Akshat-developer14/attention-bilstm-intent-router)
* **Tech:** PyTorch, ONNX Runtime, DistilBERT, Hugging Face Transformers
* **CPU Inference Acceleration:** Exported a custom PyTorch Bi-LSTM with self-attention to ONNX format, cutting inference latency by **4.3x** (16.89 ms vs. 73.52 ms) with a compact 1.19 MB footprint.
* **Robustness Evaluation:** Maintained >90% classification accuracy across 27 intents while benchmark testing against a 100-sample adversarial test set.
* 📂 **Source:** [github.com/Akshat-developer14/attention-bilstm-intent-router](https://github.com/Akshat-developer14/attention-bilstm-intent-router)

#### 📈 [Customer Churn Financial Analytics Pipeline](https://github.com/Akshat-developer14/Customer-Churn-Financial-Analysis)
* **Tech:** Python, CatBoost, Optuna, Scikit-Learn, Streamlit Cloud
* **Hyperparameter Optimization:** Built a dual-domain churn classification pipeline running Optuna across 30 trials with native categorical imbalance handling (Banking: 81.0%, Telecom: 77.0%).
* 🔗 **Live Demo:** [customer-churn.streamlit.app](https://github.com/Akshat-developer14/Customer-Churn-Financial-Analysis) *(Update with your direct Streamlit link)* | 📂 **Source:** [github.com/Akshat-developer14/Customer-Churn-Financial-Analysis](https://github.com/Akshat-developer14/Customer-Churn-Financial-Analysis)

---

### 🛠️ Development & Engineering Principles
* **Zero Data Leakage:** Preprocessing and encoding transformations are always fitted exclusively on training splits.
* **Production Over Toy Demos:** Solutions are built with connection pooling, TTL caching (Redis), role guards, and containerized workflows.
* **Fast Time-to-Value:** Clear documentation, reproducible environments (`uv` / Docker), and immediate cloud deploys.