# Feature AI / Feature Team

> **Code is the ground truth. Feature is the skeleton. The model is the interpreter.**

**Feature AI** — A deterministic AI software-development methodology built on business **Features** as the skeleton.
**Feature Team** — An engineering collaboration mode organized around Features.

---

## Table of Contents

- [Why This Document](#why-this-document)
- [Core Idea](#core-idea)
- [How the Ontology Is Built: The @FeatTag Three Steps](#how-the-ontology-is-built)
- [What the Ontology Looks Like](#what-the-ontology-looks-like)
- [How the Ontology Is Used: Serving Engineering Now, Reserved for Business Later](#how-the-ontology-is-used)
- [Relationship to the Industry](#relationship-to-the-industry)
- [A Real Case](#a-real-case)
- [Naming & Positioning](#naming--positioning)
- [Application Blueprint](#application-blueprint)
- [License](#license)

---

## Why This Document

AI coding capability has exploded, but **AI end-to-end development (requirements → design → coding → testing → deployment) is stuck on one problem**: at every step, AI needs to understand existing code — and an LLM's understanding of code is **unreliable, non-machine-verifiable, and errors compound**. Mainstream approaches (coding agents, software factories, verification gates) all do "write first, verify later." **Nobody solves "what does AI use to reliably navigate existing code."**

This methodology answers that question: **a deterministic code-structure ontology gives AI a reliable navigation map.**

## Core Idea

> **Code is always the single source of truth. The ontology is code's deterministic index (navigation map). The LLM is not a knowledge sedimentator — it is an on-demand interpreter: locate code via the structure, read it live, answer live.**

Three roles, each with a distinct job:

| Role | Responsibility | Change Frequency | Verifiability |
|---|---|---|---|
| **Code** | Single source of truth (the real implementation) | High | True by definition |
| **Ontology (structural index)** | Stable navigation skeleton (systems/features/interfaces/tables) | Low | **100% machine-verifiable** |
| **LLM (interpreter)** | Reads code live at query time; no pre-sedimentation | Per query | Errors don't accumulate |

**Core judgment**: High-frequency semantic content is **not pre-sedimented** (sedimenting = systematically producing errors that self-reinforce); low-frequency, machine-verifiable structural content **is sedimented** (this is the foundation of search and navigation).

```mermaid
flowchart TB
    subgraph G["Ground-Truth Layer · Code"]
        CODE["Codebase<br/>interfaces / flows / tables / components"]
        FT["@FeatTag human anchoring<br/>marked in place while writing code"]
    end
    subgraph O["Index Layer · Feature Ontology"]
        ONT["Ontology structure<br/>system→feature→subfeature→unit"]
        SC["deterministic script extraction<br/>no randomness · incremental confirmation"]
    end
    subgraph I["Interpretation Layer · LLM"]
        LLM["model as interpreter<br/>reads code live at query time · no pre-sedimentation"]
    end
    CODE -->|"annotate"| FT -->|"script scan"| SC --> ONT
    ONT -->|"AI navigation skeleton"| LLM
    LLM -->|"locate code via index"| CODE
    LLM -->|"produce"| DEV["delivery output<br/>requirements/design/coding/testing/deployment"]
    DEV -->|"write back to code"| CODE
```

## How the Ontology Is Built

The ontology is not "interpreted out" by an LLM — it is built by a **deterministic mechanism**, in three steps:

1. **Human anchoring**: Developers add an `@FeatTag` annotation at the code site while writing code, marking "which Feature/SubFeature this implementation unit belongs to." It lives in the same repo, same version, same change cycle as the code — **no model involved, so the "interpretation error" step simply doesn't exist**.
2. **Script extraction**: A deterministic script scans the source and extracts annotations into a structure inventory. **Same input always produces the same output — zero randomness.**
3. **Incremental update + human confirmation**: Code changes go through incremental scripts or human confirmation. **Changes are explicitly controlled — no silent drift.**

**Why this reaches 100%**: Error is compressed into a single point — "the moment the annotation is written" — and that point is fully discoverable by script verification afterward. Errors land in the "low-frequency, discoverable, non-accumulating" quadrant — which is the criterion for "safe to sediment."

**Contrast with "manually filling a Feature spreadsheet"**: filling forms is work detached from code (expensive, relies on human diligence), and omissions are **silently missing** (undiscoverable). `@FeatTag` is an action embedded in writing code (near-zero cost), and omissions are **discoverable by scripts**. Both rely on humans — but their reliability structures are completely different.

## What the Ontology Looks Like

The ontology's organizing core is the **Feature** — hence the name "Feature Ontology."

```mermaid
flowchart LR
    D["Business Domain"] --> S["System"]
    S --> F["Feature"]
    F --> SF["SubFeature"]
    SF --> U["Implementation Unit<br/>interface/flow/RPC/scheduled/table"]
    FT2["@FeatTag<br/>marks 'belongs to which Feature/SubFeature'"]
    U -. anchored by .-> FT2
```

- **Feature**: a complete, business-value-oriented capability exposed by a Bounded Context (e.g., "loan disbursement transaction").
- **SubFeature**: a capability block within a Feature that has its own independent stage goal (e.g., "loan pre-review").
- **Implementation Unit**: the minimal technical unit supporting a SubFeature (interface, flow, RPC, scheduled task, data table, etc.).

**Five-level knowledge structure**: Business Architecture → System Feature → Feature Interface → Interface Unit → Unit Detail. Levels are "progressive refinement + composition."

**`@FeatTag` marks exactly "which Feature/SubFeature this unit belongs to"** — so the ontology is naturally organized by business Feature: close to business, yet a structure developers can use.

## How the Ontology Is Used

| Sedimented content | Serves | Timing |
|---|---|---|
| **Structural layer (engineering ontology, built by @FeatTag)** | Engineering → **AI end-to-end development navigation** | **Now** |
| **Semantic layer (business ontology, business-logic interpretation)** | Business → gaining business knowledge without reading code | **After LLM interpretation becomes reliable** |

```mermaid
flowchart LR
    N["Now ✅<br/>Structural layer (engineering ontology)<br/>@FeatTag deterministic sedimentation<br/>serves AI end-to-end development"]
    F["Future ⏳<br/>Semantic layer (business ontology)<br/>business-logic knowledge channel<br/>when LLM interpretation is reliable"]
    N -->|"framework unchanged · parameters shift"| F
```

- **Now**: AI navigates code through the ontology for requirement splitting, design, coding, testing, deployment — **this is the ontology's main battlefield, already landed**.
- **Future**: the semantic layer (business knowledge channel) is added once LLM capability matures. **Not "never" — a timing choice.** Today, interpretation accuracy is too low; sedimenting it means producing errors. When capability flips the cost/benefit, it gets added.

**Why not sediment the semantic layer now**: code-interpretation errors are "high-frequency, hard-to-detect, accumulating, self-reinforcing" — once sedimented they become authoritative caches repeatedly cited, compounding errors. Structural errors are "low-frequency, discoverable, non-accumulating" — the criterion for what is safe to sediment.

## Relationship to the Industry

| Compared to | What they do | Feature AI's difference |
|---|---|---|
| **AI Agents (Devin/Copilot)** | LLM reads code + human gates | **Deterministic structural anchoring** replaces probabilistic code reading |
| **Software Factories (GienCoder/Huawei)** | Platform end-to-end + knowledge base (AI-extracted + manually curated) | **@FeatTag annotation anchoring** makes the structure 100% machine-verifiable |
| **Verification Gates (Cerebe)** | Cross-verify after production | Complementary: **structure-side** determinism (navigation), they do **verification-side** (gatekeeping) |

**One-line positioning**: not inventing new concepts, but recombining old building blocks (ontology / annotations / scripts / knowledge-index) into "a deterministic navigation skeleton for AI-era code knowledge" — **the industry validates the direction; the landing point is different.**

## A Real Case

> ⚠️ This document is the methodology release. **The real case is to be completed by running Feature AI against an actual business problem — the highest-value next step.**

**Sample case**: "Which systems contain logic related to this business behavior?"
- Business asks in natural language → term layer maps "business words" to code anchors (multiple systems) → expand along the call graph → determine participating systems + call chain → LLM summarizes, each conclusion links back to real, clickable code.
- **Search conclusions rest only on the structural layer and real code — verifiable, non-drifting** — not on a stale interpretation document.

## Naming & Positioning

- **Feature AI**: a deterministic AI software-development methodology built on business Features as the skeleton.
- **Feature Team**: an engineering collaboration mode organized around Features.
- **Feature Ontology**: a code ontology with business Features as its core.
- **FutureCode (future vision)**: after the semantic layer lands, evolves from "feature skeleton" to "the complete future-oriented ontology."
- **Slogan**: *Code is the ground truth. Feature is the skeleton. The model is the interpreter.*

## Application Blueprint

This methodology has a concrete application blueprint — a complete design of how it lands in real engineering: the multi-level split by Feature, the four technical models (online / batch / big-data / web), the @FeatTag scanning, the five-level knowledge structure, and the AGENT/SKILL harness that drives AI end-to-end development.

See **[`docs/ai_native-blueprint.md`](docs/ai_native-blueprint.md)** — the English overview of the full application blueprint — and the fully translated **[`docs/ai_native.en.html`](https://tonytang1985.github.io/FeatureAI/docs/ai_native.en.html)** (English version of the original visual blueprint, all diagrams/SVGs). The original Chinese source remains at **[`docs/ai_native.zh.html`](https://tonytang1985.github.io/FeatureAI/docs/ai_native.zh.html)**. This is the "how to land it" counterpart of this document's "why."

## License

MIT
