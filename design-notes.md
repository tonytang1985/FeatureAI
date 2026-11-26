# Feature AI — Design Notes (Full Version)

> This document records the complete design thinking and rationale behind Feature AI / Feature Team. README.md is the release version (condensed); this document is the complete body of thinking (detailed). It is the English translation of `设计思想.md`.

---

## I. Positioning: What This Is

**Feature AI is a deterministic code-knowledge architecture methodology for AI end-to-end development.**

Using business **Features** as the skeleton, it anchors the code structure into a 100% machine-verifiable ontology, letting AI navigate code and do end-to-end development on the structure — instead of having the LLM "read code and guess."

**Slogan: Code is the ground truth · Feature is the skeleton · The model is the interpreter.**

Three roles, each with a distinct job:

| Role | Responsibility | Change Frequency | Verifiability |
|---|---|---|---|
| **Code** | Single source of truth (the real implementation) | High | True by definition |
| **Ontology (structural index)** | Stable navigation skeleton (systems/features/interfaces/tables) | Low | **100% machine-verifiable** |
| **LLM (interpreter)** | Reads code live at query time; no pre-sedimentation | Per query | Errors don't accumulate |

---

## II. Core Judgment: What to Sediment Depends on Whether Error Can Be Confined to a Manageable Box

**The criterion for sedimentation is not "can it be wrong?" but "can the error be confined to the 'low-frequency, discoverable, non-accumulating' quadrant."**

| Dimension | Code interpretation (LLM sedimentation) | Structural extraction (@FeatTag) |
|---|---|---|
| Error probability | Systemic | Very low (omission/mis-tag) |
| Error nature | Self-consistent, cross-referencing, spreading | Single-point, isolated |
| Discoverability | Hard — a "wrong interpretation" looks like a "right one" | Verifiable (scripts/review/cross-check) |
| Accumulation | Accumulating, self-reinforcing, increasingly authoritative | Non-accumulating, fixed on discovery |

**Conclusion:**
- High-frequency, non-machine-verifiable **semantic content is not pre-sedimented** — sedimenting it means systematically producing errors that self-reinforce;
- Low-frequency, machine-verifiable **structural content is sedimented** — it is the foundation of search and navigation;
- **Semantic sedimentation is not a "prohibition," it is a "timing choice"** — once LLM interpretation matures and the cost/benefit flips, it gets added.

---

## III. How the Ontology Is Built: The @FeatTag Three Steps (the Source of Deterministic 100%)

The ontology is not "interpreted out" by an LLM — it is built by a **deterministic mechanism**:

1. **Human anchoring**: Developers add `@FeatTag` in place while writing code, marking "which Feature/SubFeature this implementation unit belongs to." It lives in the same repo, same version, same change cycle as the code — **no model involved, so the "interpretation error" step simply doesn't exist**.
2. **Script extraction**: A deterministic script scans source and extracts annotations into a structure inventory. **Same input always produces the same output — zero randomness**.
3. **Incremental update + human confirmation**: Code changes go through incremental scripts or human confirmation. **Changes are explicitly controlled — no silent drift**.

**Why 100%**: Error is compressed into a single point — "the moment the annotation is written" — and that point is fully discoverable by script verification afterward. Errors land in the "low-frequency, discoverable, non-accumulating" quadrant — "error is manageable," not "zero error."

**Contrast with "manually filling a Feature spreadsheet"**:

| | Manual spreadsheet | @FeatTag |
|---|---|---|
| Collection action | Detached extra work | In-place action embedded in writing code |
| Cost | High (ongoing tax) | ≈ zero (natural while coding) |
| Completeness | Omissions silently missing, undiscoverable | Omissions discoverable by scripts |
| Error nature | Silent, accumulating, undiscoverable | Visible, fixable, non-accumulating |

Both rely on humans, but their reliability structures are completely different. The spreadsheet puts errors in the "undiscoverable" quadrant; @FeatTag puts them in the "discoverable" quadrant.

---

## IV. What the Ontology Looks Like: Multi-Level Split with Feature as Skeleton

Organizing core is the **Feature**.

```
Business Domain → System → Feature → SubFeature → Implementation Unit
```

- **Feature**: a complete, business-value-oriented capability exposed by a Bounded Context (e.g., "loan transaction").
- **SubFeature**: a capability block within a Feature that has its own independent stage goal (e.g., "loan pre-review").
- **Implementation Unit**: the minimal technical unit supporting a SubFeature (interface/flow/RPC/scheduled task/data table, etc.).

**Five-level knowledge structure**: Business Architecture → System Feature → Feature Interface → Interface Unit → Unit Detail. Levels are "progressive refinement + composition."

**@FeatTag marks exactly "which Feature/SubFeature this unit belongs to"** — so the ontology is naturally organized by business Feature: close to business, yet a structure developers can use.

**The role of the multi-level split**: it is not just "the ontology result" — it is the "explanation of why the ontology is shaped this way" — it explains "why the ontology is layered this way, why split to this level, why at this granularity."

---

## V. How the Ontology Is Used: Two Lines, Two Timings

| Sedimented content | Serves | Timing |
|---|---|---|
| **Structural layer (engineering ontology, built by @FeatTag)** | Engineering → AI end-to-end development navigation | **Now** |
| **Semantic layer (business ontology, business-logic interpretation)** | Business → gaining business knowledge without reading code | **After LLM interpretation becomes reliable** |

**The two lines are not parallel — they are "foundation and building":**
1. Ontology-sedimentation methodology (@FeatTag + multi-level split) → produces the 100%-verifiable engineering ontology — the **foundation**;
2. AI end-to-end development methodology (navigation over the ontology) → AI walks through requirements/design/coding/testing/deployment on the structure — the **building on the foundation**.

Without the foundation, AI has nothing to navigate; without the building, the ontology has no use.

---

## VI. The Cross-Cutting Semantic Search Problem (What the Structural Layer Can't Do)

**Problem**: "Which systems contain logic related to this business behavior?" — the structural layer cannot answer it (systems may use different names, different implementations).

**Solution**: three indexable assets, all anchored to real code:
1. **Call graph** (expand along RPC edges) → cross-system logic distribution = call subgraph, deterministic, re-checkable;
2. **Business-term ↔ code-anchor mapping** (business word → real code location) → each entry verifiable by clicking through;
3. **Code-unit vector index** (embedding) → fallback recall of code units with mismatched names, aggregated by system.

**Key**: the index granularity is **the code itself**, not LLM-generated interpretation. Search conclusions are reliable because they rest only on the structural layer and real code — not on a stale interpretation document.

**Cost**: the term↔anchor mapping is the only semi-manual, mid-frequency, aging semantic asset that needs maintenance (but an order of magnitude smaller than full interpretation documents); the embedding index needs freshness refresh on release.

---

## VII. Ontology vs Ontology Engineering: Terminology Clarification

**"Ontology" has two senses:**
- **As result**: a formal specification of concepts + relations (TBox concept hierarchy + ABox instances);
- **As methodology**: ontology engineering — how to build it, how to verify it.

**Correspondence in this material:**
- **Multi-level split structure** = ontology **result** (the structural diagram of a software-domain ontology);
- **@FeatTag** = ontology **implementation** (how to deterministically build it);
- **Multi-level split process** = ontology **methodology** (why layered this way, how to split).

**"One root + multiple domain projections":**
- **Business ontology**: describes business itself (customer/loan/limit/promissory note) — the one root;
- **Engineering ontology / analytics ontology / operations ontology**: projections of the same business onto different functional perspectives (engineering sees implementation, analytics sees metrics, operations sees support), each with its own methodology, each producing its own result, all mapping back to the business ontology.

**Feature Ontology = the projection for the engineering domain**, skeletonized by business Feature.

---

## VIII. Relationship to the Industry (Honest Positioning)

| Compared to | What they do | Feature AI's difference |
|---|---|---|
| **AI Agents (Devin/Copilot)** | LLM reads code + human gates | Deterministic structural anchoring replaces probabilistic code reading |
| **Software Factories (GienCoder/Huawei)** | Platform end-to-end + knowledge base (AI-extracted + manually curated) | @FeatTag annotation anchoring makes the structure 100% machine-verifiable |
| **Verification Gates (Cerebe)** | Cross-verify after production | Complementary: structure-side determinism (navigation), they do verification-side (gatekeeping) |

**One-line positioning**: not inventing new concepts, but recombining old building blocks (ontology/annotations/scripts/knowledge-index) into "a deterministic navigation skeleton for AI-era code knowledge" — the industry validates the direction; the landing point is different.

**Single points are all old; the combination is new**: the real innovation is the combination of "turning the ontology into AI's deterministic navigation index + using annotation scripts to make it 100% machine-verifiable" — not any single point.

---

## IX. Boundaries of Value (Honest Assessment)

**Positioning of this methodology's value:**
- **For your own team**: high value, landable now — solving the specific scenario of high change frequency + high accuracy requirement + AI end-to-end development;
- **For the industry**: not a revolution, but a reference-worthy design combination;
- **Portability**: low — depends on the organizational precondition of @FeatTag human anchoring (only teams willing to pay the anchoring cost);
- **Novelty**: low — all are mature combinations of existing concepts (Code Intelligence / SKG / RAG / Annotation-Driven / Living Documentation);
- **The only external variable that truly matters**: the LLM interpretation capability the semantic layer depends on (a deferred line that doesn't block the main path).

**The real source of "100%"**: it comes from "human anchoring (no interpretation error) → script extraction (no randomness) → explicit confirmation (no drift)" — three stages that introduce no probabilistic error; error is compressed into the single point "the moment the annotation is written," and that point is fully discoverable by scripts afterward.

---

## X. Naming System

| Name | Meaning |
|---|---|
| **Feature AI** | A deterministic AI software-development methodology built on business Features as the skeleton |
| **Feature Team** | An engineering collaboration mode organized around Features |
| **Feature Ontology** | A code ontology with business Features as its core |
| **FutureCode** | Future vision: after the semantic layer lands, evolves from "feature skeleton" to "the complete future-oriented ontology" |

**Slogan**: Code is the ground truth, Feature is the skeleton, Model is the interpreter.

---

## XI. Remaining Items (Next Steps)

1. **Real case**: run Feature AI against an actual business problem (e.g., "which systems contain logic for a behavior"), write it up as a case — the most persuasive and highest-value next step.
2. **Reusable framework**: abstract the agent/skill into a generic reusable form (generic annotation spec + generic scanning script + generic knowledge model), release as a standalone repo.
3. **Query-set inventory**: list canonical questions, each annotated with which layer answers it (structure / call graph / embedding / term mapping / live reading).
4. **Business-readable face**: in the structure, "implementation unit" is a technical concept; the business channel needs a business-readable naming layer.
5. **Lineage**: structural sedimentation should record "which code version, which moment this structure came from," to prevent silent drift without awareness.
