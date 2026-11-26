# ai_native.html — The Application Blueprint of Feature AI

> **This HTML is the application blueprint of Feature AI — how the methodology ("Code is the ground truth. Feature is the skeleton. The model is the interpreter.") lands in real engineering: multi-level split by Feature + knowledge sedimentation + AI end-to-end development.**

**How to use**: open `docs/ai_native.html` in a browser (GitHub does not render HTML — download and open locally). The HTML itself is in **Chinese**; you can use your browser's built-in translation (e.g., Chrome auto-translate) for reading.

---

## How This Blueprint Relates to the Methodology

The Feature AI methodology (README.md / design-documentation) answers "**why**"; this blueprint answers "**how** it lands." Mapping:

| Methodology section | Blueprint part |
|---|---|
| Core idea (Code is ground truth; ontology is index; model is interpreter) | PART ONE · Solution Overview (three-in-one framework) |
| How the ontology is built (@FeatTag three steps) | PART THREE · System Knowledge Model (four tech models + components + @FeatTag scanning) |
| What the ontology looks like (multi-level split by Feature) | PART TWO · Development Flow Model + PART THREE (multi-level split process, five-level knowledge structure, feature tree) |
| AI end-to-end development methodology | PART FOUR · AGENT Design System (master/sub AGENT + SKILL tree invocation + script chaining) |
| Future vision (FutureCode) | PART FIVE · Future Outlook (server-side CLAUDE, cloud automated dev + knowledge sedimentation) |

**In one line**: the methodology is "why"; the blueprint is "how" — together they form a complete Feature AI.

---

## What the Blueprint Contains

**1. Multi-level split process (Feature as skeleton)**
```
Business Domain → System → Feature → SubFeature → Implementation Unit
```
- Definitions of Feature / SubFeature / Function Point / Implementation Unit;
- 4 categories of Features (business / tech / office / public);
- Subsystem split process (level-1/2/3 split: domain → system → subfeature → subsystem code module).

**2. System knowledge model (four technical models)**
- Online / Batch / Big-Data(TSP) / Web — concepts and components of each;
- `@FeatTag` annotation example: `@FeatTag(feat_name="loan transaction" subfeat="loan pre-review" unit_type="component" unit_name="credit review")`;
- Five-level knowledge structure: Business Architecture → System Feature → Feature Interface → Interface Unit → Unit Detail.

**3. AGENT design system (AI end-to-end driver)**
- HARNESS design philosophy;
- Master/sub AGENT + SKILL tree invocation;
- Script chaining as the AI end-to-end driver (00 domain design → 90 requirement-level deployment).

---

## Location in the Repo

```
github/
├── README.md                 # Methodology (English, entry point)
├── README.zh.md              # Methodology (Chinese)
├── FAQ.md                    # "Why" Q&A
├── design-notes.md           # Full design documentation (Chinese)
├── publishing-plan.md        # Publishing companion (Chinese)
├── LICENSE
└── docs/
    ├── ai_native.html        # Application blueprint (Chinese, open in browser)
    ├── ai_native应用思路.md   # Blueprint overview (Chinese)
    └── ai_native-application-blueprint.md # Blueprint overview (English, this file)
```

**Note**: the English README already links to `docs/ai_native.html` in the "Application Blueprint" section. This file is the English entry point for that link.

---

## Note

- This HTML is the **application blueprint**, not the methodology itself — it shows how the methodology lands in real engineering (@FeatTag scanning, knowledge sedimentation, AGENT invocation).
- It contains concrete system examples (RCBS/CRE/APS, etc.) and internal flows. **When publishing publicly, decide whether to keep internal details** (you can keep the framework and desensitize specific system data).
