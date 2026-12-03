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

### 1. Reliable structured output

LLMs are fluent but unreliable as components: malformed JSON, missing fields, plausible values that break downstream logic. I treat every model call as an untrusted API: schema-constrained generation, validation and repair loops, typed contracts between steps, and deterministic fallbacks when the model cannot comply.

```mermaid
flowchart LR
    A[Request] --> B[Schema-constrained<br/>generation]
    B --> C{Validate<br/>schema, rules, policy}
    C -- fail --> R[Repair / retry<br/>with error context]
    R --> C
    C -- still failing --> F[Deterministic fallback]
    C -- pass --> D[Downstream system]
    H[(Eval set +<br/>LLM-as-judge)] -. regression gate .-> B
```

### 2. Grounding and hallucination

Generating text is easy. Generating text that is true to its sources is not. Retrieval, extraction and summarization are designed so every claim traces back to evidence, unsupported statements are flagged before they ship, and minority signals are not drowned out by whatever is most vivid.

### 3. Trustworthy inputs in an age of generated content

Bots, low-effort input and LLM-written text now contaminate the data that models learn from and decisions rely on. A layered system combines behavioural signals with text models and returns a calibrated risk score with reasons, so every decision is tunable and auditable. Labels are scarce and adversaries adapt, and false positives hurt real users, so precision on the reject path matters more than headline accuracy.

```mermaid
flowchart LR
    R[Input] --> S1[Behavioural signals<br/>timing, patterns, consistency]
    R --> S2[Text models<br/>gibberish, duplication,<br/>off-topic, machine-written]
    S1 --> M[Calibrated risk score<br/>+ reasons]
    S2 --> M
    M --> T{Configurable<br/>threshold}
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

### 6. Classification and extraction at scale

Unstructured text only becomes useful once it is consistently labelled. Embeddings and LLMs propose a taxonomy, humans refine it, and the model applies it with confidence scores, so low-certainty cases go to review instead of silently into a dashboard.

### 7. Knowing when the model is wrong

Models degrade quietly: inputs drift, providers update weights, prompts accumulate patches. Calibrated confidence, drift monitoring and sampled human review turn silent failures into alerts, with explanations stakeholders can act on.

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
