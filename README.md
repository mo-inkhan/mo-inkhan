# Moin Khan

**Principal Data Scientist at Centiment · CTO at Eonyx Infotech**

Materials engineer by training (NIT Srinagar, Gold Medalist · IISc research). I build ML and LLM systems that hold up in production, and I care most about the parts that usually break: evaluation, data quality, cost, and failure modes.

<p>
  <img src="https://img.shields.io/badge/Applied_ML-0d1712?style=for-the-badge&labelColor=0d1712&color=238636" alt="Applied ML" />
  <img src="https://img.shields.io/badge/LLM_Systems-0d1712?style=for-the-badge&color=238636" alt="LLM Systems" />
  <img src="https://img.shields.io/badge/Evaluation-0d1712?style=for-the-badge&color=238636" alt="Evaluation" />
  <img src="https://img.shields.io/badge/Scientific_ML-0d1712?style=for-the-badge&color=238636" alt="Scientific ML" />
  <img src="https://img.shields.io/badge/Data_Quality-0d1712?style=for-the-badge&color=238636" alt="Data Quality" />
</p>

[Production work](#production-work) · [How I work](#how-i-work) · [Toolkit](#toolkit) · [Research roots](#research-roots) · [Now](#currently-thinking-about)

![Green terminal prompt connected to a branching code graph](assets/code-banner.svg)

![Highlights: Principal Data Scientist, CTO, Gold Medalist, IISc research](assets/highlights.svg)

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

### 2. Automated response-quality validation · Centiment

**Problem.** Paid panels attract speeders, straight-liners, bots and, increasingly, LLM-written answers. Bad responses silently corrupt every downstream analysis.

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

**What I built**
- A layered scoring system combining behavioural signals with text-level models.
- Decisions expressed as calibrated risk scores with reasons, not a black-box reject, so operations teams can tune thresholds per project and audit each call.

**Why it is hard.** Labels are scarce and adversarial behaviour drifts. False positives cost real respondents money and trust, so precision on the reject path matters more than headline accuracy.

### 3. Analytics, predictive modelling and platform · Centiment

- Predictive models for operational questions such as completion, quality, and fielding outcomes, built to be explainable to non-technical stakeholders.
- Application and database architecture for analytics workloads, plus deployment automation so models and AI features ship through the same pipeline as product code.

### 4. Technical leadership · Eonyx Infotech (CTO, Designated Partner)

Own architecture, hiring bar, and delivery for client products that combine software engineering with applied AI/ML: scoping what should be ML and what should be a rule, choosing build vs buy, and getting systems from prototype to monitored production.

---

## How I work

| Principle | In practice |
|---|---|
| **Evaluation before iteration** | No prompt or model change ships without an offline eval set and a regression check. |
| **Simple baseline first** | Heuristics and linear models set the bar. Complexity has to beat it measurably. |
| **Data quality is the model** | I spend more time on labelling, validation and leakage checks than on architecture search. |
| **Design for failure** | Structured outputs, schema validation, fallbacks, timeouts and cost ceilings on every LLM call. |
| **Explainability for the user, not the paper** | Every automated decision carries a reason a stakeholder can act on. |
| **Physics-informed instincts** | Materials science taught me to distrust models that fit data but violate known constraints. |

### Better questions over faster answers

I believe the best AI assistant improves the human's reasoning, not just their throughput. So I built [**rubber-duck**](https://github.com/mo-inkhan/rubber-duck), a Claude Code plugin that debugs with you one question at a time and only reveals the answer when you ask.

[![Illustrative rubber-duck session showing a follow-up question about an API timeout](assets/rubber-duck-preview.svg)](https://github.com/mo-inkhan/rubber-duck)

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

## Research roots

![Abstract lattice with two domains meeting along an irregular boundary](assets/materials-lattice.svg)

**B.Tech, Metallurgical and Materials Engineering, NIT Srinagar** · Gold Medalist, First Rank (9.212/10)

```mermaid
timeline
    title From materials to machine learning
    IISc Bengaluru : Monte Carlo + Ising model for spinodal decomposition
    NIT Srinagar : ANN property prediction for ECAP iron and Ni superalloys : ML linking NDT to destructive tests : CNN image restoration
    Industry : Principal Data Scientist, Centiment : CTO, Eonyx Infotech
```

The common thread from then to now: small, noisy, expensive data, and models that must respect the physics or the business they sit inside.

---

## Currently thinking about

- Reliable evaluation for LLM features when ground truth is subjective
- Detecting machine-generated text in adversarial, low-label settings
- Scientific ML and clinical decision support for resource-constrained healthcare

Open to conversations on applied ML, LLM systems in production, and scientific machine learning.

[Browse repositories](https://github.com/mo-inkhan?tab=repositories)
