# AI NATIVE · End-to-End Implementation Blueprint (English Overview)

> This is the English overview of the **AI NATIVE · End-to-End Implementation Blueprint** — the concrete application of Feature AI in real engineering. The full visual blueprint (Chinese, with diagrams/SVGs) is in **`docs/ai_native.html`** — download and open in a browser (browser auto-translate works).

**Subtitle**: End-to-End Implementation Based on the Feature Ontology

---

## What This Blueprint Is

The Feature AI methodology (README.md) answers "**why**"; this blueprint answers "**how it lands**." It is the concrete engineering blueprint that realizes Feature AI:

- **Development flow** (HOW) × **Knowledge model** (WHAT) × **Agent system** (WHO), unified by the common unit of **Function (Feature)**.
- It adapts to the department's development process, uses knowledge modeling as the design criterion, and completes the full flow with modern AI-agent technology.

**Relationship to Feature AI**: the three-in-one framework here (Development Flow × Knowledge Model × Agent System) is exactly the realization of "Code is the ground truth · Feature is the skeleton · The model is the interpreter."

---

## Part One · Solution Overview

**Three-in-one framework** — Development flow (HOW) × Knowledge model (WHAT) × Agent system (WHO), with **Function** as the common unit:

- **Development flow control (HOW)**: end-to-end development chain by system-function units, 10 stages: Business Requirement → 00 Domain Design (incl. system split) → 10 Outline Design → 20 Detailed Analysis → 30 Detailed Design → 40 Coding → 50 System Test → 60 System Deploy → 70 Knowledge Feedback → 80 Requirement Test (SIT/UAT) → 90 Requirement Deploy (go-live). Stages 00–70 consume knowledge; 70 writes knowledge back — a closed loop.
- **Knowledge model (WHAT)**: knowledge modeling from the technical side, extracting only **key elements** of real functions/interfaces (not generic modeling). Five-level structure: Business Architecture (manual) → System Feature → Feature Interface (subfeature) → Interface Unit → Unit Detail, each "progressively refined + composed." Carried by **knunits** (unit level: online 7 + batch 7 + big-data 6 + web 9 = 29 atomic units) + **knfeats** (feature-level composition).
- **Agent system (WHO)**: HARNESS design philosophy; master/sub AGENT + SKILL tree invocation; scripts chained into an AI end-to-end driver.

---

## Part Two · Development Flow Model

**Multi-level split process (Feature as skeleton):**

```
Business Domain → System (sub-domain) → Business Feature → SubFeature → Subsystem (code module) → Implementation Unit (interface/flow/…)
```

1. **Business Feature**: a whole independent business capability exposed by a Bounded Context (BC) toward business value — completes a full business goal, composed of SubFeatures. Boundary is the business-function closed loop (application → pre-review → final review → disbursement, etc.). *Note: transaction is a business term; service is a technical term.*
2. **SubFeature**: within a Feature, a capability block with its own independent stage goal, completed by a group of related function points.
3. **Function Point**: a minimal, independent, acceptable, business-valuable operation unit — user-triggerable, with clear input/output, completing a small business goal alone.
4. **Implementation Unit**: the minimal technical component supporting a SubFeature — carries concrete technical logic; does not provide business value independently. Types: interface, RPC, message production/consumption, flow orchestration, scheduled task, data-storage logic. Different system models (4 main types) have different implementation units.

**Feature classification (by interaction object & runtime scenario)** — 4 major categories:
- **Business features** (direct/indirect to customer): carry credit, anti-money-laundering, partner business rules; change customer/institution business state, produce business results.
- **Tech features**: platform control/observability scenarios; adjust system technical runtime state, not business rules/data.
- **Office features**: internal administration/HR/office collaboration — unrelated to core business or platform ops.
- **Public features**: neutral atomic base capabilities (identity/permission base, file/evidence base, messaging base, basic tool components, generic technical components) — no independent business goal, invoked by upper capability orchestration.

**Subsystem split process (code-module split)** — three-level split:
- Level-1 split (domain → system): from business requirements, product-design perspective, system positioning — domain split.
- Level-2 split (system → subfeature): from system requirements, outline-design thinking — subfeature split.
- Level-3 split (subfeature → subsystem code module): from business Feature/SubFeature, outline-design thinking, subsystem technical-type modules.

**Full-flow knowledge reference**: 00–70 consume knowledge; 70 writes back knowledge — closed loop. Stages 80/90 are the release/acceptance track.

---

## Part Three · System Knowledge Model

**Four base technical models**, with system-function as the unit for knowledge organization, initialization, and sedimentation.

**1. Online (联机) model** — Function technical definition: an interface call, implemented by technical means to realize a group of business functions with one or a set of flows. Front-office functions face customers (account opening, borrowing); back-office functions don't (batch, TSP tasks); standard services (face recognition, rating computation, data-source query). **7 components**: Interface (queue + SERVICE_CODE), Flow, Node Component, Scheduled Task, Store-and-Forward, RPC, Related Data Tables. A flow is invoked via interface, chains node components serially/parallel, completes other-service calls via RPC, guarantees flow closure via scheduled tasks, guarantees idempotency/at-least-once via store-and-forward. One function must have work-order data, process data, and conclusion data.

**2. Batch (批量) model** — 7 units: interface, job flow, step, tasklet, decider, RPC, batch tables.

**3. Big-data / TSP (大数据) model** — vertex-task concept: build vertex tasks at domain or function level; a big-data function = one call of an independent function's task chain, entered from the vertex task, invoking the whole backbone-task flow. 6 units: vertex task, TSP backbone task chain, TSP task component, RPC, UDF component, HIVE tables.

**4. Web model** — 9 units: page, button/link, HTTP interface, service flow, node component, RPC, store-and-forward, scheduled task, related data tables.

**5. Hybrid model (cross-domain collaboration)** — cross-system/跨-domain collaboration between models.

**@FeatTag mechanism** — for code-developed functions, mark key nodes and their component units with annotation tags; knowledge sedimentation scans only the tag:
```java
@FeatTag(feat_name="借款交易" subfeat="借款预审" unit_type="组件/定时任务/存储转发/等" unit_name="信审")
```
The same implementation unit can carry multiple tags (reuse).

**Five-level knowledge structure**: Business Architecture (manual) → System Feature → Feature Interface (subfeature) → Interface Unit → Unit Detail.

---

## Part Four · Agent Design System

**HARNESS design philosophy; master/sub AGENT + SKILL tree invocation; scripts chained as the AI end-to-end driver.**

- **Agent architecture**: master/sub AGENT hierarchy; SKILL tree invocation.
- **Two Agent execution designs**: (1) development-flow agents (00 domain design → 90 requirement deploy); (2) knowledge-model agents (function/knowledge sedimentation).
- **Execution diagram**: development flow + knowledge units.
- **Two Agent output designs**: the development-flow output system (req → design → code → test → deploy artifacts) + the knowledge-model output system (knunits/knfeats inventories).

**Closed loop**: 00–70 consume knowledge, 70 writes knowledge back — knowledge keeps regenerating with development.

---

## Part Five · Future Outlook

**Server-side CLAUDE · cloud automated development operation**:
- Requirements submitted to the cloud; the cloud daily executes the full requirement development flow and knowledge sedimentation automatically;
- Developers review/confirm outputs on the client side;
- Log in to the service side by CLAUDE SESSION ID to restore sessions and adjust outputs.

---

## Appendices

- **Appendix A**: C4 vs DDD vs the development-flow — comparative analysis.
- **Appendix B**: traditional requirements-analysis content vs our approach.
- **Appendix C**: options vs structural decisions vs means.

---

## Relationship to the Repo

```
github/
├── README.md                          # Methodology (English, entry point)
├── FAQ.md / FAQ.en.md                 # "Why" Q&A
├── design-notes.md                    # Full design thinking (English)
├── 设计思想.md / README.zh.md         # Chinese counterparts
├── 发布文案.md                        # Publishing plan (Chinese)
├── LICENSE
└── docs/
    ├── ai_native.html                 # Full visual blueprint (Chinese, open in browser)
    ├── ai_native-blueprint.md         # English overview (this file)
    ├── ai_native-application-blueprint.md # English entry for the html
    ├── ai_native应用思路.md           # Chinese overview of the blueprint
```

**Note**: the original `ai_native.html` remains the canonical full blueprint (Chinese, with all diagrams/SVGs). This English overview faithfully captures its structure and core content for international readers.
