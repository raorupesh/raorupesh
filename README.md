<h1 align="center">Rupeshwar Rao</h1>

<p align="center">
  <strong>Software Engineer</strong> · 3+ Years Experience · Open to Full-Time Roles in the USA
</p>

<p align="center">
  <a href="mailto:rupesh.inquiries@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white"/></a>
  <a href="https://linkedin.com/in/raorupeshwar"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white"/></a>
  <a href="https://leetcode.com/raorupesh"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat&logo=leetcode&logoColor=white"/></a>
</p>

---

## Hi, I'm Rupesh 👋

Most engineers use AI APIs. I fine-tune them.

I build full-stack systems end-to-end from a custom emotional-classification model on Azure OpenAI
to the Angular frontend that makes non-deterministic output feel reliable to a real user.
Three plus years of production backend experience. Open to SDE and cloud roles in the USA.

---

## Tech stack

| | |
|---|---|
| **Languages** | C#, TypeScript, JavaScript, Python, C++20, Dart |
| **Backend** | .NET, Node.js, Express.js, FastAPI, REST APIs, Microservices |
| **Frontend** | Angular, Next.js, React, D3.js, TailwindCSS |
| **Databases** | PostgreSQL, MongoDB, MySQL, SQLite |
| **Cloud & DevOps** | AWS, Azure App Service, Azure AD, Docker, CI/CD |
| **Auth & APIs** | JWT, OAuth 2.0, Google SSO, Swagger/OpenAPI |
| **AI/ML & Data** | OpenAI Azure (fine-tuned), Gemini API, scikit-learn, statsmodels, pandas, networkx |
| **Testing & Quality** | GoogleTest, pytest, Mocha/Chai, ASan/UBSan, static analysis |

---

## Projects

<sub>Newest first.</sub>

### 🔍 CodeScope: Code Search Server in C++
<sub>Nov 2026</sub>

Indexes source trees with a trigram inverted index, intersects posting lists shortest-first, and verifies
matches with Boyer-Moore-Horspool. Served over a JSON REST API and a web UI, fed by incremental ingestion
(change detection, crash-safe on-disk index, snapshot swaps). 79 GoogleTest tests, CI on gcc/clang/MSVC with ASan/UBSan.

`C++20` `CMake` `Inverted index` `REST API` `GoogleTest` `Docker`
[GitHub →](https://github.com/raorupesh/CodeScope)

---

### 🕸️ Causeway: Root-Cause Analysis for Distributed Systems
<sub>Sep 2026</sub>

Builds a causal service graph from per-service latency, error-rate, and throughput time series using
Granger causality (Bonferroni-corrected), flags anomalies with an Isolation Forest, and walks the graph
back to rank the likely root cause. FastAPI backend + React/D3 dashboard with incident replay.
Runs end-to-end on synthetic traces with a planted cascading failure, which it correctly identifies.

`Python` `FastAPI` `statsmodels` `networkx` `scikit-learn` `React 19` `TypeScript` `D3.js`
[GitHub →](https://github.com/raorupesh/Causeway)

---

### 🩺 PyAudit: Python Code-Health CLI
<sub>Aug 2026</sub>

One command (`pyaudit scan <path>`) runs six audits (complexity, static analysis, dead code, security,
dependency CVEs, test coverage) and rolls them into a weighted health score with terminal/HTML/JSON reports,
a CI quality gate (`--ci --min-score`), and before/after regression comparison. Built with Claude Code as an AI coding agent.

`Python` `Typer` `pylint` `bandit` `pip-audit` `radon` `coverage.py` `Jinja2`
[GitHub →](https://github.com/raorupesh/PyAudit)

---

### 🔒 SecureOnboard Demo: IDOR / OWASP AppSec
<sub>Nov 2025</sub>

Deliberately vulnerable app (MODE=vulnerable) paired with a patched version (MODE=patched).
Demonstrates broken object-level authorization (OWASP A01) end-to-end: exploit, impact, and fix.

`Express.js` `React` `RBAC` `OWASP Top 10` `JWT`
[GitHub →](https://github.com/raorupesh/SecureOnboard)

---

### 🧠 EchoJournal: AI Mood Tracking SaaS
<sub>Apr 2025</sub>

Full-stack journaling platform with a **fine-tuned OpenAI Azure model** for emotional classification.
The "Memories" feature reframes past entries as success stories using prompt engineering + model output handling.

`Angular` `Node.js` `MongoDB` `Azure App Service` `OpenAI Azure (fine-tuned)` `Google SSO`
[GitHub →](https://github.com/raorupesh/EchoJournal-Mood-Booster)

---

### More projects

| When | Project | What it is | Stack |
|---|---|---|---|
| Feb 2026 | [Remorph](https://github.com/raorupesh/Remorph) | AST-aware AI refactoring CLI with side-by-side diffs and a pre-commit hook, 9 languages | Node.js, Gemini API |
| Apr 2025 | [Mean](https://github.com/raorupesh/Mean_Blogging_Platform) | Medium-style blogging platform: JWT auth (HTTP-only cookies), Swagger docs, transactional email, call scheduling | Next.js 14, TypeScript, PostgreSQL, Drizzle ORM |
| Feb 2025 | [SpendMate](https://github.com/raorupesh/SpendMate) | Offline-first bill-splitting app that queues changes locally and syncs when back online | Flutter, Dart, Firebase |
| Jan 2025 | [Churn Prediction](https://github.com/raorupesh/Ecommerce-Predective-Analysis) | E-commerce churn model: Random Forest (94.2% accuracy), neural network (ROC AUC 0.971), Mean Shift segmentation | Python, scikit-learn |

---

## Engineering Interests

- Distributed Systems & Event-Driven Architecture
- Cloud-Native Infrastructure & Platform Engineering
- API Design & Developer Experience
- Performance Engineering & Observability
- AI Applications in Production Systems
- Scalability & Reliability Engineering

---

## Open Source & Research

- Published research paper: *Smart Parking System using Machine Learning and Internet of Things*
- Contributing to .NET and cloud tooling ecosystem

---
