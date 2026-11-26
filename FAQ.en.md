# FAQ — Why It Is Designed This Way

Frequently asked questions about Feature AI / Feature Ontology. This is the "why" behind the design — the part most likely to spark discussion.

---

## Q1: Why not sediment business-logic semantics — have an LLM pre-interpret code into documents?

Because code-interpretation errors are "**high-frequency, hard-to-detect, accumulating, self-reinforcing**" — once sedimented into a knowledge base or search results, they become authoritative caches repeatedly cited, compounding errors, which is more dangerous than not sedimenting at all. Structural errors, by contrast, are "**low-frequency, discoverable, non-accumulating**."

The criterion is not "can it be wrong?" but "**when wrong, can the error be found and fixed at low cost?**" Code interpretation cannot be confined to the "low-frequency, discoverable, non-accumulating" box, so it is not sedimented; the structural layer fits in that box, so it is worth sedimenting.

## Q2: @FeatTag is applied by humans — humans err too. Why claim 100%?

True — omissions/mis-tags can happen, though the probability is low. The 100% claim rests on **compressing error into a single point**:

1. **Human anchoring** (@FeatTag lives in the same repo, same version, same change cycle as the code) — no model involved, so the "interpretation error" step simply doesn't exist;
2. **Script extraction** — deterministic execution: same input always produces the same output, zero randomness;
3. **Incremental confirmation** — changes are explicitly controlled, no silent drift.

Error can only enter the system "at the moment the annotation is written," and that point is **fully discoverable by script verification afterward** (omissions are discoverable by scanning; mis-tags are discoverable by review/cross-checking). This is "error is manageable," not "zero error."

## Q3: Is a structural ontology enough for AI end-to-end reliability? Aren't verification gates more important?

The two are **complementary**, not substitutes:

- **Structural ontology** solves "what does AI use to reliably **navigate** existing code" — the **input side**;
- **Verification gates** (e.g., multi-model arbitration + commit-bound evidence) solve "how to **gate** what AI produced" — the **output side**.

This methodology focuses on the input side — because the industry is doing output-side verification, but **nobody solves input-side navigation**.

## Q4: Why "sediment structure now, sediment semantics later"?

It is a **timing choice**, not a permanent abandonment.

- **Now**: LLM interpretation accuracy is too low; sedimenting it means producing errors — so the semantic layer is not done;
- **Future**: once LLM capability matures and interpretation becomes reliable, the cost/benefit flips — the semantic layer (business knowledge channel) gets added.

The framework is unchanged; the parameters shift. This is not "never sediment semantics" — it is "not cost-effective now, and the boundary moves as AI capability improves."

## Q5: How is this different from DDD, C4, enterprise architecture (TOGAF)?

Same family of "domain/feature/architecture layering" thinking, but a different landing point:

- **DDD / C4 / TOGAF**: describe **the structure of the system itself** (architecture descriptions for humans);
- **Feature Ontology**: turns that structure into an **AI-navigable deterministic index** — the ontology is an operable layer for AI, not a descriptive diagram for humans.

The difference: one describes, one navigates; one is for humans, one is for AI.

## Q6: Is this just another buzzword? Is it actually implemented?

Honest answer:

- The **thinking** is complete (structural sedimentation + semantics deferred + deterministic mechanism);
- The **structural layer** (@FeatTag) is already landed in real engineering;
- The **semantic layer** (business channel) depends on LLM capability and is explicitly on the roadmap;
- The **real case** is being validated; the release version keeps a placeholder.

"Future" is not fantasy — it is "structural layer landed now + a clear path for the future."

## Q7: Manually filling a Feature spreadsheet vs @FeatTag — both rely on humans. What's the difference?

The difference is in **cost structure and reliability structure**:

| | Manual spreadsheet | @FeatTag |
|---|---|---|
| Collection action | Detached **extra work** | In-place action **embedded in writing code** |
| Cost | High (ongoing tax) | ≈ zero (natural while coding) |
| Completeness | Omissions are **silently missing**, undiscoverable | Omissions are **discoverable by scripts** |
| Error nature | Silent, accumulating, undiscoverable | Visible, fixable, non-accumulating |

Both rely on humans, but their reliability structures are completely different. The spreadsheet puts errors in the "undiscoverable" quadrant; @FeatTag puts them in the "discoverable" quadrant.

## Q8: What is the relationship between the ontology-sedimentation methodology and the AI end-to-end development methodology?

They are **foundation and building**, not parallel:

1. **Ontology-sedimentation methodology** (@FeatTag + multi-level split) → produces the 100%-verifiable engineering ontology — the **foundation**;
2. **AI end-to-end development methodology** (navigation over the ontology) → lets AI walk through requirements/design/coding/testing/deployment on the structure — the **building on the foundation**.

Without the foundation, AI has nothing to navigate; without the building, the ontology has no use. Together they form the complete methodology.

## Q9: What is the relationship between business ontology, engineering ontology, and analytics ontology?

**One root + multiple domain projections**:

- **Business ontology**: describes business itself (customer/loan/limit/promissory note) — **the one root**;
- **Engineering ontology / analytics ontology / operations ontology**: projections of the same business onto different functional perspectives (engineering sees implementation, analytics sees metrics, operations sees support) — each has its own methodology, each produces its own result, all map back to the business ontology.

Feature Ontology is the projection for the **engineering** domain, skeletonized by business Feature — close to business, yet usable by engineering.

## Q10: The ontology-sedimentation methodology — is its result a business ontology, and the AI end-to-end methodology — is it an engineering ontology?

Precisely:

- The ontology-sedimentation methodology **is ontology engineering**; its current output is the **engineering ontology** (structural layer, built by @FeatTag). The **business ontology** (semantic layer) is its future goal, awaiting reliable LLM interpretation.
- The **AI end-to-end development methodology is ontology engineering applied to the engineering domain** — like the multi-level split process is ontology engineering applied to engineering-ontology modeling. One "builds" (produces the structure), one "uses" (drives development on the structure).
