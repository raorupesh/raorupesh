<p align="center">
  <img width="100%" src="assets/header.svg" alt="Rupeshwar Rao · Backend systems and developer tools. 500K+ daily transactions, 40% lower API latency and 6+ hours saved weekly on reporting.">
</p>
<p align="center">
  <a href="https://rupeshwar.com"><img src="assets/portfolio.svg" width="22%" alt="Portfolio"></a>
  <a href="https://rupeshwar.com/Rupeshwar-Rao-Resume.pdf"><img src="assets/resume-button.svg" width="22%" alt="Resume"></a>
  <a href="https://www.linkedin.com/in/raorupeshwar"><img src="assets/linkedin.svg" width="22%" alt="LinkedIn"></a>
  <a href="mailto:rupesh.inquiries@gmail.com"><img src="assets/email.svg" width="22%" alt="Email"></a>
</p>

I built microservices at **ZS Associates** and automated reporting at **Seattle University**. Now I build tools that help engineers see what happens when systems fail.

## One database slows down. Which service breaks next?

[![Causeway incident replay showing a database pool failure spreading across services](assets/incident.gif)](https://rupeshwar.com/causeway/)

**[Causeway](https://github.com/raorupesh/Causeway)** turns OpenTelemetry traces into a map of the incident. [Replay the incident](https://rupeshwar.com/causeway/), then [see how I rank likely causes](https://github.com/raorupesh/Causeway/blob/main/ARCHITECTURE.md).

<table>
<tr>
<td width="50%" valign="top">

### [Tollgate](https://github.com/raorupesh/tollgate)

**Which traces survive a traffic spike?**

[![Tollgate interactive demo](assets/gateway.svg)](https://rupeshwar.com/tollgate/)

My Go gateway keeps slow and failed traces, redacts sensitive fields and pushes back when the backend stalls.

[▶ Watch the 90-second demo](https://rupeshwar.com/tollgate/)

[![Tollgate build](https://github.com/raorupesh/tollgate/actions/workflows/ci.yml/badge.svg)](https://github.com/raorupesh/tollgate/actions/workflows/ci.yml)

</td>
<td width="50%" valign="top">

### [Dropline](https://github.com/raorupesh/Dropline)

**What if checkout runs twice?**

[![Dropline flash sale storefront](https://raw.githubusercontent.com/raorupesh/Dropline/main/docs/assets/storefront.png)](https://github.com/raorupesh/Dropline/blob/main/docs/STOREFRONT.md)

I built a flash sale simulator in .NET with PostgreSQL and Redis to test retries, worker failures and AI spending limits.

[▶ Try checkout](https://rupeshwar.com/dropline/) · [Recovery drills ↗](https://github.com/raorupesh/Dropline/blob/main/docs/RESILIENCE.md)

[![Dropline verification](https://github.com/raorupesh/Dropline/actions/workflows/verify.yml/badge.svg)](https://github.com/raorupesh/Dropline/actions/workflows/verify.yml)

</td>
</tr>
</table>

## Explore the code

[Search C++ files](https://rupeshwar.com/codescope/) · [Compare Python reports](https://rupeshwar.com/pyaudit/) · [Replay an outage](https://rupeshwar.com/causeway/)

<p align="center">
  <a href="https://github.com/raorupesh/CodeScope"><img src="assets/codescope-card.svg" width="32%" alt="CodeScope: Jump to a definition (C++20)"></a>
  <a href="https://github.com/raorupesh/PyAudit"><img src="assets/pyaudit-card.svg" width="32%" alt="PyAudit: Run six code checks (Python)"></a>
  <a href="https://github.com/raorupesh/Causeway"><img src="assets/causeway-card.svg" width="32%" alt="Causeway: Trace an incident (Python + React)"></a>
</p>

<details>
<summary><strong>More projects in applied AI, security and mobile development</strong></summary>

* [EchoJournal](https://github.com/raorupesh/EchoJournal-Mood-Booster): Mood tracking with a fine-tuned Azure OpenAI classifier and an Angular interface.
* [Remorph](https://github.com/raorupesh/Remorph): AI refactoring CLI with syntax tree analysis and side-by-side diffs.
* [SecureOnboard](https://github.com/raorupesh/SecureOnboard): A demonstration of object-level authorization in onboarding workflows.
* [SpendMate](https://github.com/raorupesh/SpendMate): A Flutter bill splitter that queues offline edits and syncs when connectivity returns.
* [Mean](https://github.com/raorupesh/Mean_Blogging_Platform): A Next.js blogging platform with PostgreSQL and transactional email.
* [Customer churn prediction](https://github.com/raorupesh/Ecommerce-Predective-Analysis): Comparing random forests and neural networks for e-commerce retention.

[Profile design and maintenance](ENGINEERING.md) · [MIT for my contributions](LICENSE)

</details>
