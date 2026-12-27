<h1 align="center">Rupeshwar Rao</h1>
<p align="center">
  <strong>Software Engineer · Backend systems, observability and developer tools</strong><br>
  3+ years of experience · Open to full-time roles in the United States
</p>
<p align="center">
  <a href="https://rupeshwar.com"><strong>Portfolio</strong></a> &nbsp; · &nbsp;
  <a href="https://rupeshwar.com/Rupeshwar-Rao-Resume.pdf"><strong>Résumé</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/raorupeshwar">LinkedIn</a> &nbsp; · &nbsp;
  <a href="mailto:rupesh.inquiries@gmail.com">Email</a>
</p>

At **ZS Associates**, I built microservices supporting **500,000+ daily transactions** and reduced API latency by **40%**. At **Seattle University Events**, I built dashboards that saved the team **6+ hours of manual reporting each week**.

My favorite engineering problems start with a failure. What happens when a trace backend slows down, a checkout request arrives twice, or one failing service sets off alarms across an entire system?

## Featured systems

### [Tollgate](https://github.com/raorupesh/tollgate) · What should survive a traffic spike?

I built a Go gateway that receives OpenTelemetry traces over gRPC and HTTP. When the destination slows down, a bounded queue limits memory use and the gateway signals senders to back off. It redacts sensitive fields and keeps slow and failed traces while sampling routine traffic.

**[Watch the 90-second demo](https://rupeshwar.com/tollgate/)** · [Read the engineering case study](https://github.com/raorupesh/tollgate/blob/main/portfolio/Tollgate-Case-Study.md)

### [Dropline](https://github.com/raorupesh/Dropline) · Can a retry settle the same order twice?

I built a flash sale simulator with .NET 10, PostgreSQL and Redis. I tested duplicate settlement, queue ordering and recovery after a worker stops. When a shopper delegates a purchase to an AI agent, the server checks spending limits and approval rules before allowing checkout.

[Explore the storefront](https://github.com/raorupesh/Dropline/blob/main/docs/STOREFRONT.md) · [Review recovery drills](https://github.com/raorupesh/Dropline/blob/main/docs/RESILIENCE.md) · [See the agent security tests](https://github.com/raorupesh/Dropline/blob/main/docs/THREAT_MODEL.md)

### [Causeway](https://github.com/raorupesh/Causeway) · Which service should I investigate first?

Causeway turns OpenTelemetry traces into timelines of latency, errors and throughput. I used Granger causality to rank likely starting points for an incident and built a React and D3 dashboard to replay how failures spread.

[Watch an incident replay](https://github.com/raorupesh/Causeway/blob/main/docs/screens/replay.gif) · [Explore the scoring model](https://github.com/raorupesh/Causeway/blob/main/ARCHITECTURE.md)

## Developer tools and web engineering

* **[CodeScope](https://github.com/raorupesh/CodeScope) · C++20**: I built a trigram index to narrow searches before checking exact matches. The server reindexes changed files and lets you jump from a search result to a C or C++ definition.
* **[PyAudit](https://github.com/raorupesh/PyAudit) · Python**: One scan combines complexity, static analysis, dead code, security, dependencies and coverage into a [prioritized report](https://github.com/raorupesh/PyAudit/blob/main/docs/images/screenshots/html-report.png). Run it in a terminal or browser.
* **[Portfolio](https://github.com/raorupesh/Portfolio) · React and TypeScript**: I built [rupeshwar.com](https://rupeshwar.com) with lazy loading, self-hosted fonts, keyboard navigation and reduced motion support. It runs on Cloudflare Pages.

<details>
<summary><strong>More projects in applied AI, security and mobile development</strong></summary>

* [EchoJournal](https://github.com/raorupesh/EchoJournal-Mood-Booster): Mood tracking with a fine-tuned Azure OpenAI classifier and an Angular interface.
* [Remorph](https://github.com/raorupesh/Remorph): AI refactoring CLI with syntax tree analysis and side-by-side diffs.
* [SecureOnboard](https://github.com/raorupesh/SecureOnboard): A demonstration of object-level authorization in onboarding workflows.
* [SpendMate](https://github.com/raorupesh/SpendMate): A Flutter bill splitter that queues offline edits and syncs when connectivity returns.
* [Mean](https://github.com/raorupesh/Mean_Blogging_Platform): A Next.js blogging platform with PostgreSQL and transactional email.
* [Customer churn prediction](https://github.com/raorupesh/Ecommerce-Predective-Analysis): Comparing random forests and neural networks for e-commerce retention.

</details>

## Get in touch

I'm interested in backend, cloud and full-stack engineering roles in the US. Reach me at [rupesh.inquiries@gmail.com](mailto:rupesh.inquiries@gmail.com) or connect on [LinkedIn](https://www.linkedin.com/in/raorupeshwar).
