# Moin Khan

**Principal Data Scientist at Centiment**

Materials engineer by training. I build ML and LLM systems that hold up in production, and I care most about the parts that usually break: evaluation, data quality, cost, and failure modes.

<p>
  <img src="https://img.shields.io/badge/Applied_ML-0d1712?style=for-the-badge&color=238636" alt="Applied ML" />
  <img src="https://img.shields.io/badge/LLM_Systems-0d1712?style=for-the-badge&color=238636" alt="LLM Systems" />
  <img src="https://img.shields.io/badge/Evaluation-0d1712?style=for-the-badge&color=238636" alt="Evaluation" />
  <img src="https://img.shields.io/badge/Scientific_ML-0d1712?style=for-the-badge&color=238636" alt="Scientific ML" />
  <img src="https://img.shields.io/badge/Data_Quality-0d1712?style=for-the-badge&color=238636" alt="Data Quality" />
</p>

[Production work](#production-work) · [Tools](#tools-i-build) · [Toolkit](#toolkit) · [Education](#education) · [Now](#currently-thinking-about)

![Green terminal prompt connected to a branching code graph](assets/code-banner.svg)

![Focus areas: LLM systems, evaluation, data quality, scientific ML](assets/highlights.svg)

---

## Production work

Most of my work runs inside commercial products, so the code is private. These are the systems and the decisions behind them.

### 1. LLM-assisted survey generation and summarization · Centiment

**Problem.** Researchers spend hours drafting questionnaires and reading thousands of open-ended responses. Generic LLM output is fluent but methodologically weak: leading questions, double-barrelled items, summaries that over-weight vivid outliers.

```mermaid
flowchart LR
    A[Research brief] --> B[Schema-constrained<br/>generation]
    B --> C{Validation<br/>bias, logic, scales}
    C -- fail --> B
    C -- pass --> D[Survey in field]
    D --> E[Open-ended responses]
    E --> F[Theme clustering]
    F --> G[Grounded summary<br/>with cited responses]
    H[(Eval set +<br/>LLM-as-judge)] -. regression gate .-> B
    H -. regression gate .-> G
```

**What I built**
- A generation pipeline that turns a research brief into a structured survey (question types, logic, answer scales) with schema-constrained output instead of free text.
- Summarization that groups themes first and summarizes second, so every claim traces back to supporting responses.
- An evaluation harness: rubric-based LLM grading plus human-labelled reference sets, run on every prompt or model change, so regressions surface before customers see them.

**Trade-offs I owned.** Model choice per step by cost and latency, not by default. Structured outputs and validation over prompt cleverness. Grounding and citation over "nicer" prose.

### 2. Automated response-quality validation

Paid panels attract speeders, straight-liners, bots and, increasingly, LLM-written answers. Bad responses silently corrupt every downstream analysis.

```mermaid
flowchart LR
    R[Response] --> S1[Behavioural signals<br/>timing, patterns, consistency]
    R --> S2[Text models<br/>gibberish, copy-paste,<br/>off-topic, machine-written]
    S1 --> M[Calibrated risk score<br/>+ reasons]
    S2 --> M
    M --> T{Per-project<br/>threshold}
    T -- low risk --> OK[Accept]
    T -- uncertain --> HR[Human review]
    T -- high risk --> RJ[Reject with audit trail]
    HR -. labels .-> S2
```

A layered scoring system combines behavioural signals with text-level models and returns a calibrated risk score with reasons, not a black-box reject, so operations teams can tune thresholds per project and audit each call. Labels are scarce and adversarial behaviour drifts. False positives cost real respondents money and trust, so precision on the reject path matters more than headline accuracy.

### 3. Analytics, predictive modelling and platform · Centiment

- Predictive models for operational questions such as completion, quality, and fielding outcomes, built to be explainable to non-technical stakeholders.
- Application and database architecture for analytics workloads, plus deployment automation so models and AI features ship through the same pipeline as product code.

---

## Tools I build

**[rubber-duck](https://github.com/mo-inkhan/rubber-duck)** · A Claude Code plugin that debugs with you through questions instead of answers. It narrows the problem one step at a time and reveals the solution only when you ask.

[![rubber-duck session narrowing an API timeout to a root cause through three questions](assets/rubber-duck-preview.svg)](https://github.com/mo-inkhan/rubber-duck)

---

## Toolkit

<p>
  <img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,sklearn,ts,php,laravel,postgres,mysql,docker,githubactions,aws&theme=dark" alt="Python, PyTorch, TensorFlow, scikit-learn, TypeScript, PHP, Laravel, PostgreSQL, MySQL, Docker, GitHub Actions, AWS" />
</p>

| Area | Depth |
|---|---|
| **Modelling** | NumPy, SciPy, pandas, statistical inference, calibration, Monte Carlo methods |
| **LLM systems** | OpenAI and Anthropic APIs, structured outputs, RAG, embeddings, LLM-as-judge evaluation, agentic tooling |
| **Engineering** | REST APIs, database design, CI/CD, cloud deployment, observability and cost tracking |

---

## Education

![Abstract lattice with two domains meeting along an irregular boundary](assets/materials-lattice.svg)

**B.Tech, Metallurgical and Materials Engineering · NIT Srinagar**

---

## Currently thinking about

- Reliable evaluation for LLM features when ground truth is subjective
- Detecting machine-generated text in adversarial, low-label settings
- Scientific ML and clinical decision support for resource-constrained healthcare

Open to conversations on applied ML, LLM systems in production, and scientific machine learning.

[Browse repositories](https://github.com/mo-inkhan?tab=repositories)
