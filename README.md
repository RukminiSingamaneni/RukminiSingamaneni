<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bento-dark.svg" />
  <img src="./assets/bento-light.svg" alt="Rukmini Singamaneni: AI Product Engineer" width="100%" />
</picture>

## ✦ About

I design and deploy production-grade generative AI and agentic systems that solve real problems in healthcare and financial services. My focus is multi-agent orchestration, retrieval-augmented generation, and translating complex business requirements into scalable, compliant AI solutions. I'm strongest at building reliable agent workflows, optimizing prompts for consistency, and ensuring systems remain observable and trustworthy at scale. I combine hands-on engineering with governance rigor—shipping working code that passes audits.

## ✦ Selected work

| Project | What it does | Impact | Stack |
|---------|------------|--------|-------|
| **chartfaith** | Validates LLM-drafted discharge summaries against encounter notes for factual contradictions | Reduces clinical documentation risk | Python, BM25, scikit-learn |
| **fantrap** | Guards text-to-SQL queries against unsafe or misleading execution in finance systems | Prevents bad queries reaching production | Python, DuckDB, SQLGlot, OpenAI APIs |
| **asofrag** | Answers HR handbook questions using policy clauses in force on a specified date with validated citations | Ensures policy compliance in real time | Python, RAG, pgvector, OpenAI APIs |
| **endstate** | Deterministic evaluation harness for travel-rebooking agents testing booking outcomes and fare-rule violations | Validates agent reliability across trials | Python, Pydantic, pytest |
| **routeset** | Routes bank complaints using conformal prediction to return plausible queues and auto-route only unambiguous cases | Reduces manual triage overhead | Python, OpenAI APIs, conformal prediction |
| **stalefact** | Compares LLM conversation-memory strategies on fact retention and stale answers in insurance claims | Improves memory reliability in long conversations | Python, TF-IDF, regex token counting |

<details><summary>Agentic AI for Automated Financial Data Analysis, in depth</summary>

**The problem**: Financial teams needed autonomous systems to retrieve, clean, and analyze datasets at scale while maintaining interpretability and speed in reporting.

**The approach**: Designed an agentic AI system with semantic retrieval of financial context using Pinecone, time-series forecasting with Prophet and LSTM, and anomaly detection via XGBoost. Built an interactive Streamlit dashboard supporting natural-language queries and autonomous agent-driven reporting.

**The result**: Delivered actionable financial insights and autonomous data storytelling.

</details>

<details><summary>Hospital Bed & Resource Management Agent, in depth</summary>

**The problem**: ICU, ventilator, and bed availability required real-time coordination across departments to prevent bottlenecks and emergency delays.

**The approach**: Architected a multi-agent system using predictive analytics to forecast resource demand and agent-based coordination logic to trigger proactive allocation and escalation.

</details>

## ✦ Experience

| Period | Role | Company | Highlights |
|--------|------|---------|-----------|
| *Aug 2025 – Present* | Agentic AI / GenAI Engineer | UnitedHealthcare | Architected serverless multi-agent systems using AWS Bedrock and LangGraph; engineered RAG pipelines with FAISS and pgvector; established observability and performance monitoring with AWS CloudWatch and MLflow; managed prompt lifecycle and version control using MLflow and GitLab in alignment with Agentic SDLC practices. |
| *Oct 2023 – Jul 2024* | Junior Data Scientist | HCL Technologies | Developed predictive models for credit default and risk profiling using XGBoost and Scikit-learn; engineered scalable data pipelines with Apache Spark and Hadoop; designed dashboards using Tableau; resolved data quality issues with business analysts, enhancing reporting reliability. |
| *Oct 2022 – Sep 2023* | Software Engineer | V dot Technologies | Deployed automated ETL pipelines using AWS Glue and Lambda; automated infrastructure provisioning with AWS CloudFormation; implemented CI/CD automation using AWS CodePipeline and Docker. |

## ✦ Credentials

- **Master of Science** in Computer Science & Information Systems, Concordia University Wisconsin (June 2026)
- **Bachelor of Technology** in Electronics and Communication Engineering, JNTU, Kakinada, India (June 2023)
- **PCAP – Certified Associate Python Programmer**

## ✦ Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,r,tensorflow,pytorch,sklearn,kafka,postgres,mongodb,docker,git,githubactions,gitlab&theme=dark&perline=8" alt="py, r, tensorflow, pytorch, sklearn, kafka, postgres, mongodb, docker, git, githubactions, gitlab" />
</p>

<p align="center"><a href="mailto:rukminisingamaneni03@gmail.com"><b>Email</b></a> &nbsp;·&nbsp; <a href="https://github.com/RukminiSingamaneni"><b>GitHub</b></a></p>

## ✦ Projects

- [chartfaith](https://github.com/RukminiSingamaneni/chartfaith) — A Python tool for clinical documentation teams that checks LLM-drafted discharge-summary claims against encounter notes for factual contradictions.
- [endstate](https://github.com/RukminiSingamaneni/endstate) — A deterministic evaluation harness for teams testing travel-rebooking agents against booking outcomes, fare-rule violations, and repeated-trial reliability.
- [fantrap](https://github.com/RukminiSingamaneni/fantrap) — A guarded text-to-SQL pipeline helps finance teams query an accounts-receivable warehouse while catching unsafe or misleading SQL before execution.
- [asofrag](https://github.com/RukminiSingamaneni/asofrag) — A Python RAG tool for HR teams that answers handbook questions using the policy clauses in force on a specified date and validates citations.
- [credit-scorecard](https://github.com/RukminiSingamaneni/credit-scorecard) — A Python credit-risk scorecard simulator for lenders, comparing reject-inference strategies against the hidden outcomes of declined applicants.
- [stalefact](https://github.com/RukminiSingamaneni/stalefact) — A Python evaluation toolkit for researchers and claims teams comparing LLM conversation-memory strategies on fact retention and stale answers in synthetic…
- [routeset](https://github.com/RukminiSingamaneni/routeset) — A complaint-routing tool for bank operations teams that uses conformal prediction to return plausible queues and auto-routes only unambiguous cases.
- [judgeaudit](https://github.com/RukminiSingamaneni/judgeaudit) — A Python tool for ML teams that audits LLM judges for bias and human-label agreement, then recalculates release win rates with answer lengths equalised.
- [prior-shift-monitor](https://github.com/RukminiSingamaneni/prior-shift-monitor) — A Python tool for clinical ML teams that estimates prevalence shifts, corrects triage probabilities and flags when label-shift assumptions fail.
- [clauseanchor](https://github.com/RukminiSingamaneni/clauseanchor) — A Python tool for in-house legal teams that reviews contracts against a negotiation playbook and reports only findings anchored to verifiable text.
