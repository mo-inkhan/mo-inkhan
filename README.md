# Moin Khan

**Principal Data Scientist at [Centiment](https://www.centiment.co)**

<a href="https://moinkhan.dev"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=FF7F50&vCenter=true&width=640&lines=LLM+systems+that+hold+up+in+production;No+eval%2C+no+ship.;Every+claim+needs+a+receipt.;Silent+failures+are+the+loudest." alt="LLM systems that hold up in production. No eval, no ship. Every claim needs a receipt." /></a>

The long version lives at **[moinkhan.dev](https://moinkhan.dev)**, the formal one on **[LinkedIn](https://www.linkedin.com/in/mo-inkhan/)**, and the short one is **[hello@moinkhan.dev](mailto:hello@moinkhan.dev)**.

I work at Centiment, a market research platform, where I lead data science across LLM-powered product features, data quality and fraud detection, predictive analytics, and the ML infrastructure that ships them to production.

I build ML and LLM systems that hold up in production, and I care most about the parts that usually break: evaluation, data quality, cost, and failure modes.

[Hard problems, shipped](#hard-problems-shipped) · [On my radar](#on-my-radar) · [Get in touch](#get-in-touch)

<p align="center"><img src="assets/code-banner.svg" alt="Coral terminal prompt connected to a branching code graph" /></p>

<p align="center"><img src="assets/highlights.svg" alt="Focus areas: LLM systems, evaluation, data quality, scientific ML" /></p>

<br />

---

<br />

<a id="hard-problems-shipped"></a>

## <img src="assets/tag-shipped.svg" alt="n = 7" height="26" align="absmiddle" /> Hard problems, shipped

Most of my work runs inside commercial products, so the code is private. These are the problems and how I approach them.

### ▸ Contracts, not vibes
*Reliable structured output*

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

### ▸ Every claim needs a receipt
*Grounding and hallucination*

Generating text is easy. Generating text that is true to its sources is not. Retrieval, extraction and summarization are designed so every claim traces back to evidence, unsupported statements are flagged before they ship, and minority signals are not drowned out by whatever is most vivid.

### ▸ Garbage in, confidently out
*Trustworthy inputs in an age of generated content*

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

### ▸ No eval, no ship
*Evaluation as a release gate*

An LLM feature without evals is a demo. Every prompt, model or retrieval change replays against a golden set, gets scored on quality, cost and latency, and is blocked automatically when a guardrail metric regresses, even if the headline numbers improve.

<p align="center"><img src="assets/eval-gate.svg" alt="Evaluation run where a cheaper candidate is blocked because faithfulness regressed" /></p>

### ▸ Every token has a price tag
*Making LLMs affordable at scale*

Token spend grows faster than usage if nobody is watching. I route each step to the smallest model that passes its eval, cache and batch where outputs are deterministic enough, and track cost per feature so trade-offs are explicit decisions rather than surprises on an invoice.

### ▸ From text chaos to taxonomy
*Classification and extraction at scale*

Unstructured text only becomes useful once it is consistently labelled. Embeddings and LLMs propose a taxonomy, humans refine it, and the model applies it with confidence scores, so low-certainty cases go to review instead of silently into a dashboard.

### ▸ Silent failures are the loudest
*Knowing when the model is wrong*

Models degrade quietly: inputs drift, providers update weights, prompts accumulate patches. Calibrated confidence, drift monitoring and sampled human review turn silent failures into alerts, with explanations stakeholders can act on.

<br />

---

<br />

<a id="on-my-radar"></a>

## <img src="assets/tag-radar.svg" alt="still training" height="26" align="absmiddle" /> On my radar

<p align="center"><img src="assets/materials-lattice.svg" alt="Abstract lattice with two domains meeting along an irregular boundary" /></p>

- **Trustworthy AI.** Calibration, abstention and provenance, so LLM systems know what they do not know and can show their work.
- **Evaluating without ground truth.** Reliable evals for open-ended output, and the biases of LLM-as-judge.
- **Agent reliability.** Error compounding across long-horizon tool use, and evals that measure whole tasks, not single turns.
- **Reasoning models and test-time compute.** When extra thinking tokens pay off in production, and when they are expensive theatre.
- **Detecting machine-generated text.** Why detectors and watermarks break under paraphrasing, and what robust provenance could look like.

<br />

---

<br />

<a id="get-in-touch"></a>

## <img src="assets/tag-contact.svg" alt="model.predict(you)" height="26" align="absmiddle" /> Get in touch

<p align="center"><img src="assets/status.svg" alt="Status: shipping evals and guardrails, reading about LLM-judge bias, debugging JSON, coffee at 87%" /></p>

Open to conversations on applied ML, LLM systems in production, and scientific machine learning. Say [hello@moinkhan.dev](mailto:hello@moinkhan.dev), or find me on [LinkedIn](https://www.linkedin.com/in/mo-inkhan/).

<p align="center">
  <a href="https://github.com/mo-inkhan">
    <img src="https://streak-stats.demolab.com/?user=mo-inkhan&amp;background=1a0f0b&amp;border=4f2a1e&amp;stroke=4f2a1e&amp;ring=ff7f50&amp;fire=ff9b7a&amp;currStreakNum=fdf0eb&amp;sideNums=fdf0eb&amp;currStreakLabel=ff7f50&amp;sideLabels=ff9b7a&amp;dates=c99a89&amp;border_radius=14" alt="GitHub contribution streak and total contributions" />
  </a>
</p>

[Browse repositories](https://github.com/mo-inkhan?tab=repositories)

<p align="center"><sub>Built with markdown, SVG and an unreasonable amount of coffee · <a href="#moin-khan">back to top ↑</a></sub></p>
