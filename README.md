# Moin Khan

**Principal Data Scientist at [Centiment](https://www.centiment.co)**

I work at Centiment, a market research platform, where I lead data science across LLM-powered product features, data quality and fraud detection, predictive analytics, and the ML infrastructure that ships them to production.

Materials engineer by training. I build ML and LLM systems that hold up in production, and I care most about the parts that usually break: evaluation, data quality, cost, and failure modes.

<p>
  <img src="https://img.shields.io/badge/Applied_ML-1a0f0b?style=for-the-badge&color=ff7f50" alt="Applied ML" />
  <img src="https://img.shields.io/badge/LLM_Systems-1a0f0b?style=for-the-badge&color=ff7f50" alt="LLM Systems" />
  <img src="https://img.shields.io/badge/Evaluation-1a0f0b?style=for-the-badge&color=ff7f50" alt="Evaluation" />
  <img src="https://img.shields.io/badge/Scientific_ML-1a0f0b?style=for-the-badge&color=ff7f50" alt="Scientific ML" />
  <img src="https://img.shields.io/badge/Data_Quality-1a0f0b?style=for-the-badge&color=ff7f50" alt="Data Quality" />
</p>

[Problems I work on](#problems-i-work-on) · [Now](#currently-thinking-about)

![Coral terminal prompt connected to a branching code graph](assets/code-banner.svg)

![Focus areas: LLM systems, evaluation, data quality, scientific ML](assets/highlights.svg)

---

## Problems I work on

Most of my work runs inside commercial products, so the code is private. These are the problems and how I approach them.

### ▸ Reliable structured output

LLMs are fluent but unreliable as components: malformed JSON, missing fields, plausible values that break downstream logic. I treat every model call as an untrusted API: schema-constrained generation, validation and repair loops, typed contracts between steps, and deterministic fallbacks when the model cannot comply.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#22130d','primaryTextColor':'#fdf0eb','primaryBorderColor':'#ff7f50','lineColor':'#ff7f50','secondaryColor':'#2e1810','tertiaryColor':'#1a0f0b','edgeLabelBackground':'#1a0f0b','fontFamily':'Segoe UI, Helvetica, Arial'}}}%%
flowchart LR
    A[Request] --> B[Schema-constrained<br/>generation]
    B --> C{Validate<br/>schema, rules, policy}
    C -- fail --> R[Repair / retry<br/>with error context]
    R --> C
    C -- still failing --> F[Deterministic fallback]
    C -- pass --> D[Downstream system]
    H[(Eval set +<br/>LLM-as-judge)] -. regression gate .-> B
```

### ▸ Grounding and hallucination

Generating text is easy. Generating text that is true to its sources is not. Retrieval, extraction and summarization are designed so every claim traces back to evidence, unsupported statements are flagged before they ship, and minority signals are not drowned out by whatever is most vivid.

### ▸ Trustworthy inputs in an age of generated content

Bots, low-effort input and LLM-written text now contaminate the data that models learn from and decisions rely on. A layered system combines behavioural signals with text models and returns a calibrated risk score with reasons, so every decision is tunable and auditable. Labels are scarce and adversaries adapt, and false positives hurt real users, so precision on the reject path matters more than headline accuracy.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#22130d','primaryTextColor':'#fdf0eb','primaryBorderColor':'#ff7f50','lineColor':'#ff7f50','secondaryColor':'#2e1810','tertiaryColor':'#1a0f0b','edgeLabelBackground':'#1a0f0b','fontFamily':'Segoe UI, Helvetica, Arial'}}}%%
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

### ▸ Evaluation as a release gate

An LLM feature without evals is a demo. Every prompt, model or retrieval change replays against a golden set, gets scored on quality, cost and latency, and is blocked automatically when a guardrail metric regresses, even if the headline numbers improve.

![Evaluation run where a cheaper candidate is blocked because faithfulness regressed](assets/eval-gate.svg)

### ▸ Making LLMs affordable at scale

Token spend grows faster than usage if nobody is watching. I route each step to the smallest model that passes its eval, cache and batch where outputs are deterministic enough, and track cost per feature so trade-offs are explicit decisions rather than surprises on an invoice.

### ▸ Classification and extraction at scale

Unstructured text only becomes useful once it is consistently labelled. Embeddings and LLMs propose a taxonomy, humans refine it, and the model applies it with confidence scores, so low-certainty cases go to review instead of silently into a dashboard.

### ▸ Knowing when the model is wrong

Models degrade quietly: inputs drift, providers update weights, prompts accumulate patches. Calibrated confidence, drift monitoring and sampled human review turn silent failures into alerts, with explanations stakeholders can act on.

---

## Currently thinking about

![Abstract lattice with two domains meeting along an irregular boundary](assets/materials-lattice.svg)

- **Evaluating without ground truth.** Reliable evals for open-ended LLM output, and the known biases of LLM-as-judge: position, verbosity and self-preference.
- **Detecting machine-generated text.** Why detectors and watermarks break under paraphrasing, and what robust provenance could look like.
- **Reasoning models and test-time compute.** When spending more tokens on thinking pays off in production, and when it is expensive theatre.
- **Agent reliability.** Long-horizon tool use, error compounding across steps, and evals that measure whole tasks, not single turns.
- **Synthetic data and model collapse.** Training and evaluating on LLM-generated data without amplifying the model's own blind spots.
- **Calibration and uncertainty in LLMs.** Getting models to know what they do not know, so systems can abstain or escalate.
- **Distillation and small models.** Compressing frontier capabilities into cheap, private, task-specific models.
- **Interpretability in practice.** Using sparse features and probing to debug real failures, not just study toy ones.
- **Clinical decision support.** Scientific ML and LLMs for early detection in resource-constrained healthcare.

Open to conversations on applied ML, LLM systems in production, and scientific machine learning.

[Browse repositories](https://github.com/mo-inkhan?tab=repositories)
