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

[Problems I work on](#problems-i-work-on) · [Toolkit](#toolkit) · [Now](#currently-thinking-about)

![Green terminal prompt connected to a branching code graph](assets/code-banner.svg)

![Focus areas: LLM systems, evaluation, data quality, scientific ML](assets/highlights.svg)

---

## Problems I work on

Most of my work runs inside commercial products, so the code is private. These are the problems and how I approach them.

### 1. Turning research intent into rigorous surveys

Generic LLM output is fluent but methodologically weak: leading questions, double-barrelled items, broken skip logic. I build generation pipelines that turn a research brief into a structured, schema-validated survey, with checks for bias, logic and scale design before anything reaches a respondent.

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

### 2. Summaries people can trust

Summarizing thousands of open-ended answers is easy. Summarizing them faithfully is not. Themes come first and prose second, so every claim in a summary traces back to the responses that support it, and vivid outliers never outweigh the majority.

### 3. Keeping bad data out

Paid panels attract speeders, straight-liners, bots and, increasingly, LLM-written answers. Bad responses silently corrupt every downstream analysis. A layered system combines behavioural signals with text models and returns a calibrated risk score with reasons, so every decision is tunable and auditable. Labels are scarce and fraud adapts, and false positives cost real people money, so precision on the reject path matters more than headline accuracy.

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

### 4. Evaluation as a release gate

An LLM feature without evals is a demo. Every prompt, model or retrieval change replays against a golden set, gets scored on quality, cost and latency, and is blocked automatically when a guardrail metric regresses, even if the headline numbers improve.

![Evaluation run where a cheaper candidate is blocked because faithfulness regressed](assets/eval-gate.svg)

### 5. Making LLMs affordable at scale

Token spend grows faster than usage if nobody is watching. I route each step to the smallest model that passes its eval, cache and batch where outputs are deterministic enough, and track cost per feature so trade-offs are explicit decisions rather than surprises on an invoice.

### 6. Coding open text at scale

Researchers need open-ended answers mapped to consistent codes across waves and studies. Embeddings and LLM classification propose a codebook, humans refine it, and the model applies it with confidence scores so low-certainty cases go to review instead of silently into a chart.

### 7. Forecasting before fielding

How long will a study take to fill, what will it cost, and will a niche audience be reachable at all? Predictive models on historical fielding data estimate incidence, completion and time to field, so projects are priced and planned on evidence instead of gut feel, and explained in terms account teams can act on.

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

## Currently thinking about

![Abstract lattice with two domains meeting along an irregular boundary](assets/materials-lattice.svg)

- Reliable evaluation for LLM features when ground truth is subjective
- Detecting machine-generated text in adversarial, low-label settings
- Scientific ML and clinical decision support for resource-constrained healthcare

Open to conversations on applied ML, LLM systems in production, and scientific machine learning.

[Browse repositories](https://github.com/mo-inkhan?tab=repositories)
