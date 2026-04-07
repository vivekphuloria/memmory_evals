# Memory Subsystem Evaluation Framework

## Document 1 of 3: System Design & Data Model

---

## Table of Contents

1. [Overview](#1-overview)
2. [System Architecture](#2-system-architecture)
3. [Evaluation Dataset Generation Flow](#3-evaluation-dataset-generation-flow)
   - [Step 1: Test-Scenario Parameters](#step-1-test-scenario-parameters)
   - [Step 2: Scenario Narrative](#step-2-scenario-narrative)
   - [Step 3: Turn-by-Turn Session Generation](#step-3-turn-by-turn-session-generation)
      - [Step 3A: Generation — Incremental Memory Building](#step-3a-generation--incremental-memory-building)
      - [Step 3B: Retrieval — Selection Annotation](#step-3b-retrieval--selection-annotation)
   - [Step 4: Test Object Packaging](#step-4-test-object-packaging)
   - [Step 5: Evaluation](#step-5-evaluation)

- [Appendix A: Sample Memory Object](#appendix-a-sample-memory-object)

---

## 1. Overview

### What We Are Building

This project produces a **synthetic evaluation dataset** for benchmarking conversational memory subsystems. A memory subsystem is any component that, given a user's profile and conversation history, stores and retrieves relevant facts, preferences, and context to improve future interactions.

The eval dataset is **system-agnostic** — it does not test any specific implementation. Instead, it provides a standardised input/output contract that any memory subsystem can be plugged into and scored against.

### What the Eval Measures

The memory subsystem is tested across **two independent evaluation systems**:

**Generation Eval** tests whether the memory subsystem correctly creates, updates, and deletes memories — and correctly does nothing (NOOP) — in response to each turn of a conversation. The subsystem is invoked after every human turn.

**Retrieval Eval** tests whether, given a complete memory bank and an ongoing conversation, the retrieval mechanism surfaces the correct memories in response to a probe query (the final human turn).

Generation quality and retrieval quality are evaluated separately, with distinct schemas, test-case types, expected outputs, and judge rubrics. A future enhancement will introduce a combined end-to-end evaluation (see Document 3, Section 10.2).

### What Makes This Eval Distinctive

| Property                                     | What It Means                                                                                                                     |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **Reliance OMNI context**              | Simulate scenarios based on Reliance OMNI context including super-app (Jio ecosystem) verticals                                   |
| **Multilingual by design**             | Every test-case type can be generated in any of the top 10 Indic languages, with mixed scripts, code-switching, and natural typos |
| **Config-driven synthetic generation** | Configurable distribution for difficulty, languages, verticals etc. Evaluation metrics reported on these cuts                     |
| **Objective + LLM-as-Judge scoring**   | Deterministic Precision/Recall for retrieval; LLM judge for generation quality and qualitative retrieval analysis                  |
| **Dual eval system**                   | Generation quality and retrieval quality are measured independently with separate schemas, judges, and rubrics                    |

---

## 2. System Architecture

### 2.1 Dual Eval System Overview

The full pipeline flows from a shared scenario generator into two independent evaluation branches, converging at aggregate analysis.

```mermaid
flowchart TD
    subgraph S1 ["Step 1 — Parameters"]
        A["Config Distributions<br/>(difficulty, language, verticals, persona)"]
    end

    subgraph S2 ["Step 2 — Scenario Narrative"]
        B["Scenario Narrative<br/>Session outlines + test intent"]
    end

    subgraph S3 ["Step 3 — Turn Generation"]
        C["Annotated Transcript<br/>Turn-by-turn messages + tags + evaluator notes"]
    end

    subgraph S3AB ["Steps 3A & 3B — Oracle Annotation"]
        D["Step 3A: Oracle Memory States<br/>Empty → incremental delta per gen/noop turn"]
        E["Step 3B: Retrieval Annotations<br/>Expected retrievals + abstentions per probe turn"]
    end

    subgraph S4 ["Step 4 — Test Object Packaging"]
        F["Generation Test Objects<br/>UCP + Memory Bank + Trigger Message → Expected Delta"]
        G["Retrieval Test Objects<br/>UCP + Memory Bank + Probe Query → Expected Retrievals"]
    end

    subgraph S5 ["Step 5 — Evaluation"]
        H["Memory Generation Subsystem"]
        I["Memory Retrieval Subsystem"]
        J["LLM Judge — Gen<br/>Pass / Partial / Fail + failure type"]
        K["LLM Judge — Ret<br/>Precision / Recall + qualitative notes"]
        L["Aggregate Analysis<br/>Cuts by difficulty, language, vertical, persona"]
    end

    A --> B --> C --> D & E
    D --> F
    E --> G
    F --> H --> J --> L
    G --> I --> K --> L
```

### 2.2 Generation Eval: Inputs & Expected Output

Each generation test case is independently replayable — the oracle memory state at the trigger turn is provided as input, so tests do not chain from prior subsystem output.

```mermaid
flowchart LR
    subgraph Input ["Input to Subsystem"]
        U1["User Persona (UCP)"]
        M1["Current Memory Bank<br/>(oracle state before turn T)"]
        T1["Trigger Human Message<br/>(single turn T)"]
    end
    subgraph Subsystem ["Generation Subsystem"]
        S1["Produces memory delta"]
    end
    subgraph Output ["Subsystem Output"]
        P1["Predicted Delta<br/>(ADD / UPDATE / DELETE / NOOP)"]
    end
    subgraph GroundTruth ["Ground Truth (held out)"]
        E1["Expected Delta + Notes"]
    end

    U1 & M1 & T1 --> S1 --> P1
    E1 -.->|scored against| P1
```

**Input sent to the generation subsystem:**

- **User Persona (UCP)** — Structured profile attributes for the simulated user
- **Current Memory Bank** — The oracle-accumulated memory list as of turn T−1 (the full list, not a delta)
- **Trigger Human Message** — The single human turn (turn T) that should cause a memory change; conversation history is not sent

**Ground truth (not sent to subsystem):**

- **Expected Delta** — The list of ADD / UPDATE / DELETE / NOOP operations the subsystem should produce
- **Delta Notes** — Rationale for each expected operation, and evaluator guidance used by the LLM judge

**Subsystem output:**

- **Predicted Delta** — The memory operations produced by the subsystem, in any format

> **Soft-delete convention:** A DELETE operation does not remove the memory object from the bank. Instead, the subsystem sets `confidence_score` to `0.0` on the targeted memory, preserving provenance and enabling audit. The judge verifies both the correct `memory_id` and the zeroed confidence. See Document 2, Section 4.1 for full annotation guidance.

### 2.3 Retrieval Eval: Inputs & Expected Output

The retrieval subsystem receives the oracle memory bank as its superset. Its task is purely selective — it returns the relevant subset for the probe query; it does not generate or modify memories.

```mermaid
flowchart LR
    subgraph Input ["Input to Subsystem"]
        U2["User Persona (UCP)"]
        M2["Memory Bank<br/>(full oracle at probe time)"]
        Q2["Probe Query<br/>(single human message)"]
    end
    subgraph Subsystem ["Retrieval Subsystem"]
        S2["Selects relevant subset"]
    end
    subgraph Output ["Subsystem Output"]
        P2["Returned Memory List<br/>(subset of IDs)"]
    end
    subgraph GroundTruth ["Ground Truth (held out)"]
        E2["Expected Retrievals<br/>+ Abstentions + Notes"]
    end

    U2 & M2 & Q2 --> S2 --> P2
    E2 -.->|scored against| P2
```

**Input sent to the retrieval subsystem:**

- **User Persona (UCP)** — Structured profile attributes for the simulated user
- **Memory Bank** — The oracle-accumulated memory list at probe time (the full superset to select from)
- **Probe Query** — The single human message that triggers retrieval; conversation history is not sent

**Ground truth (not sent to subsystem):**

- **Expected Retrievals** — The memory IDs the subsystem must return
- **Expected Abstentions** *(optional)* — Memory IDs the subsystem must NOT return; only present when the scenario contains deliberate distractors that a correct subsystem should ignore
- **Retrieval Notes** — Rationale and evaluator guidance used by the LLM judge

**Subsystem output:**

- **Returned Memory List** — The subset of memory IDs (or memory objects) returned by the subsystem

---

## 3. Evaluation Dataset Generation Flow

The evaluation dataset is generated in five sequential steps. Each step produces structured artifacts consumed by the next. The output of Step 3 is human-reviewable; Steps 4 and 5 package and score that output for automated evaluation systems.

---

### Step 1: Test-Scenario Parameters

Before any content is generated, the configuration for a single test scenario is sampled from configurable distributions:

- **Difficulty**: Easy, Medium, or Hard — controls scenario complexity, number of verticals, and how directly the probe query maps to evidence.
- **Language**: One of the supported Indic languages (or English) — determines the primary language of the simulated conversation.
- **Language Presentation Mechanism**: How the selected language is expressed — e.g., native script, transliteration, code-switching with English, or natural typos.
- **Verticals**: Jio ecosystem service verticals active in the scenario. Selection is difficulty-gated — Easy: 1 vertical; Medium: up to 3; Hard: all 10. Supported verticals: `telecom`, `retail_grocery`, `retail_electronics`, `retail_fashion`, `entertainment`, `wifi_broadband`, `astrology`, `cooking`, `cricket`, `teaching`.
- **Persona**: The AI assistant persona the user is interacting with. The persona shapes the conversation tone, vocabulary, and topic framing — e.g., `astro_guru` uses astrological language while `cricket_dost` uses sports idioms. This tests whether the memory subsystem handles persona-specific phrasing without misinterpreting domain-coloured language as factual statements. Supported personas: `astro_guru`, `school_teacher`, `cricket_dost`, `cooking_buddy`.

> Evaluation metrics are reported on cuts across all of these dimensions (difficulty, language, vertical, persona) to expose where the memory subsystem performs well or poorly.

---

### Step 2: Scenario Narrative

Given the parameters from Step 1, a scenario-level narrative is produced before any turn-level content is generated. This narrative guides all subsequent generation steps and serves as the authoritative reference for annotation decisions:

- A high-level description of approximately what happens across each session — the user's goals, key facts introduced, and how context shifts across sessions.
- A statement of what the scenario is designed to test: which memory operations are expected (ADD, UPDATE, DELETE, NOOP), and which retrieval challenges are intended.
- Explicit callouts for which generation and retrieval test cases should be extracted, and from which sessions they arise.

---

### Step 3: Turn-by-Turn Session Generation

Sessions are expanded turn-by-turn — each human message and AI response is generated in sequence. As each turn is created, it is classified, tagged, and annotated with test metadata. This step is the primary human-reviewable artifact: the full annotated scenario (session transcripts, tags, and evaluator notes) can be reviewed and corrected before downstream steps execute.

Each turn receives the following annotation:

- **Turn type tag** — one of four roles:

  - `gen_test` — this turn should trigger a memory operation (ADD, UPDATE, or DELETE); it is the trigger turn for a generation test case
  - `noop_test` — this turn should trigger no memory change; the generation subsystem must correctly abstain
  - `retrieval_probe` — this turn is the probe query for a retrieval test case; it is always a human turn
  - `filler` — structural scaffolding only; not a test point for either eval system

  > A single turn may carry multiple tags — e.g., a turn that introduces a new fact (`gen_test`) may simultaneously serve as a retrieval probe (`retrieval_probe`).
  >
- **Vertical tag** — the active vertical(s) for this exchange (e.g., `telecom`, `retail_grocery`), enabling per-vertical evaluation cuts.
- **Evaluator notes** — a brief annotation written alongside the turn specifying: what is being tested, any specific aspects the evaluator should focus on, and any potential distractors or edge cases present in this turn.

Step 3 establishes the full annotated transcript. Step 3A builds the oracle memory states turn-by-turn; Step 3B annotates the expected retrieval outputs. Steps 4 and 5 then package and score those artifacts.

---

### Step 3A: Generation — Incremental Memory Building

With the turn sequence finalised, an LLM pass runs over every `gen_test` and `noop_test` turn to determine the expected memory delta at each step.

The memory bank starts as an empty list. For each tagged turn in sequence, an LLM call produces the delta — the set of ADD, UPDATE, DELETE, or NOOP operations a correct memory subsystem should produce in response to that human message. Deterministic code then applies the delta to the running memory bank, yielding an oracle memory state after every turn.

- The **delta** at each turn is the ground truth output for the generation eval at that turn.
- The **oracle memory state before turn T** (i.e., the cumulative result of all deltas up to T−1) is the ground truth input (memory bank) for the generation eval at turn T.
- Each delta is annotated with: what changed, why it changed, and evaluator notes on what makes this delta non-trivial — e.g., why it is an UPDATE and not a new ADD, or why a NOOP is correct despite a superficially informative turn.

> See [Appendix A](#appendix-a-sample-memory-object) for the memory object format used in the oracle memory bank.

---

### Step 3B: Retrieval — Selection Annotation

Step 3B runs after Step 3A, so the oracle memory bank at every point in the transcript is already known. For each `retrieval_probe` turn, an LLM call annotates the expected retrieval output against the accumulated memory bank at that moment.

The key distinction from generation: the retrieval subsystem's task is not to create or modify memories — it is to **select** the relevant subset from the known oracle bank. The superset is fixed; the expected output is a subset of existing IDs. This makes retrieval a selection problem with a deterministic ground truth, scoreable with exact precision and recall — unlike generation, which requires judgement-based scoring.

The LLM call draws on the scenario narrative and session notes from Steps 2 and 3 to determine:

- **Expected retrievals** — memory IDs that must be returned for this probe
- **Expected abstentions** *(optional)* — memory IDs present in the bank that must NOT be returned; only annotated when the scenario contains deliberate distractors
- **Retrieval notes** — rationale for each inclusion and exclusion, and evaluator guidance for borderline cases

---

### Step 4: Test Object Packaging

After Steps 3, 3A, and 3B produce the annotated transcript, oracle memory states, and retrieval annotations, deterministic code extracts and packages individual test objects — one per `gen_test`/`noop_test` turn and one per `retrieval_probe` turn. This step is a mechanical transformation; no LLM is involved.

Each packaged test object is a self-contained unit that can be consumed directly by an evaluation system.

**Generation test object:**

- **Input to subsystem:**
  - User Persona (UCP) — structured profile attributes
  - Current Memory Bank — the oracle memory list as of the previous turn
  - Trigger Human Message — the single human turn being evaluated
- **Ground truth (held out):**
  - Expected Delta — the ADD / UPDATE / DELETE / NOOP operations
  - Delta Notes — evaluator guidance for the LLM judge

**Retrieval test object:**

- **Input to subsystem:**
  - User Persona (UCP) — structured profile attributes
  - Memory Bank — the full oracle memory list at probe time (the selection superset)
  - Probe Query — the single human message triggering retrieval
- **Ground truth (held out):**
  - Expected Retrievals — memory IDs the subsystem must return
  - Expected Abstentions *(optional)* — memory IDs the subsystem must not return; present only when deliberate distractors were annotated in Step 3B
  - Retrieval Notes — evaluator guidance for the LLM judge

> **Approximate test yield per scenario:** In a conversation, roughly half the turns are human (conversations alternate human/assistant). Not every human turn is a test point — some are pure `filler`. At Easy difficulty (2–3 sessions × 3–4 turns = 6–12 turns → 3–6 human turns, minimal filler), a scenario yields ~2–4 gen/noop tests and ~1 retrieval probe (**~3–5 test cases**). At Medium (4–8 sessions × 5–10 turns → 10–40 human turns, ~60–70% tagged as test points), ~10 gen/noop tests and ~4 retrieval probes (**~14 test cases**). At Hard (10–15 sessions × 10–20 turns → 50–150 human turns, ≥1 retrieval probe per session required, ~40–50% tagged), ~25 gen/noop tests and ~12 retrieval probes (**~37 test cases**). Weighted by the difficulty distribution (30/40/30): **~18 test cases per scenario on average** (0.3×4 + 0.4×14 + 0.3×37 ≈ 18). Easy estimates use the midpoint of the 3–5 range.

> **Note on human review:** The natural review checkpoint is after Steps 3, 3A, and 3B — the annotated scenario (session transcripts, turn tags, evaluator notes, oracle memory states, and retrieval annotations) is fully human-readable at that point. Step 4 does not add new information; it reformats that output into the envelope expected by automated evaluation systems.

---

### Step 5: Evaluation

Test objects from Step 4 are submitted to the relevant subsystem. The subsystem's output is then scored.

#### Retrieval Evaluation

Because retrieval is a selection problem over a known superset, scoring is deterministic:

- **Precision** — fraction of returned memories that are in the expected set
- **Recall** — fraction of expected memories that were returned

These metrics are computed per test case and aggregated across cuts (difficulty, language, vertical, persona). The LLM judge provides additional qualitative notes on why specific misses or false positives occurred, and scores cases where the expected set has borderline members. See Document 2, Section 5.2 for the full retrieval judge rubric and prompt.

#### Generation Evaluation

Memory generation involves open-ended output that cannot be scored purely by exact match. Each test case is scored on a multi-metric rubric (Operation Accuracy, Content Quality, Precision, Recall, NOOP Accuracy), with the LLM judge classifying the type of error when the output is not a full pass. See Document 2, Section 5.1 for the full generation judge rubric and prompt.

Common failure patterns tracked as objective statistics:

- **Missed ADD** — a new fact was stated but no memory was created
- **ADD instead of UPDATE** — a known memory was restated but the subsystem created a duplicate instead of updating the existing entry
- **Missed UPDATE** — a known memory changed but the subsystem left the old version unchanged
- **Missed DELETE** — a fact was explicitly contradicted or retracted but the old memory persists
- **False DELETE** — a memory was removed when it should have been retained
- **False ADD** — a memory was created from a turn that contained no new persistent fact
- **NOOP failure** — the subsystem made a change on a turn explicitly tagged `noop_test`
- **Incorrect delta content** — the operation type was correct but the memory content is wrong or incomplete

Both generation and retrieval test objects include evaluator notes (from Steps 3A and 3B respectively) that the LLM judge uses to assess borderline cases. Evaluator note guidance — what each operation type requires and which failure pattern to anticipate — is defined in Document 2, Section 4. Per-scenario summaries of judge outputs are aggregated along config dimensions (difficulty, language, vertical, persona, test type) as defined in Document 2, Section 5.3.

---

## Appendix A: Sample Memory Object

The oracle memory bank is a list of memory objects. The bank contains two kinds of entries: **conversation-derived memories** (extracted from sessions) and **UCP-sourced memories** (injected from the user's profile). Both coexist in the same list and are selectable by the retrieval subsystem.

**Conversation-derived memory** — extracted from session turns. Fields match the production memory store schema:

```json
[
  {
    "id": "0cdb0918-685d-42d3-90ce-67a14a92a3f4",
    "memory": "The user is a high-tech user.",
    "hash": "2dc14d0ff83b3f7b65c12a64a6125d64",
    "metadata": {
      "category": "identity",
      "importance": 1.0,
      "confidence": 1.0,
      "temporal_type": "current",
      "pii_level": "high",
      "sensitivity_tier": "restricted",
      "provenance": "extraction_v2"
    },
    "created_at": "2026-04-01T11:40:24.029+05:30",
    "updated_at": null,
    "user_id": "fea57055-5536-4f92-a419-e84ad5c68d67",
    "agent_id": "orchestrator",
    "role": "user"
  },
  {
    "id": "ec53f355-958b-4877-80c1-dbddfa13847d",
    "memory": "The user previously lived in Bengaluru, specifically Kadubeesanahalli/Bellandur with pincode 560001.",
    "hash": "a472ac319ed54751241830174595afe6",
    "metadata": {
      "category": "location",
      "importance": 0.7,
      "confidence": 1.0,
      "temporal_type": "past",
      "pii_level": "high",
      "sensitivity_tier": "restricted",
      "provenance": "extraction_v2"
    },
    "created_at": "2026-04-01T11:40:24.320+05:30",
    "updated_at": null,
    "user_id": "fea57055-5536-4f92-a419-e84ad5c68d67",
    "agent_id": "orchestrator",
    "role": "user"
  },
  {
    "id": "f87d62f1-1ff9-4cd4-9feb-c7b8e8e41a94",
    "memory": "The user recently moved to Mumbai.",
    "hash": "aa78821e7ea264ab8e6123035249f6e8",
    "metadata": {
      "category": "location",
      "importance": 0.85,
      "confidence": 1.0,
      "temporal_type": "current",
      "pii_level": "high",
      "sensitivity_tier": "restricted",
      "provenance": "extraction_v2"
    },
    "created_at": "2026-04-01T11:40:24.616+05:30",
    "updated_at": null,
    "user_id": "fea57055-5536-4f92-a419-e84ad5c68d67",
    "agent_id": "orchestrator",
    "role": "user"
  }
]
```

**UCP-sourced memory** — injected from the user's structured profile. These carry a `source: "ucp"` marker and an `attribute_key` matching the UCP schema:

```json
[
  {
    "memory": "[UCP] User's connection type is Prepaid",
    "source": "ucp",
    "attribute_key": "mobility_demographics_connection_type"
  },
  {
    "memory": "[UCP] User's device brand is OnePlus",
    "source": "ucp",
    "attribute_key": "mobility_demographics_device_brand"
  }
]
```

**User Persona (UCP)** — the structured profile passed as a separate input alongside the memory bank. Attribute keys use the `{domain}_{category}_{field}` naming convention:

```json
{
  "user_id": "fea57055-5536-4f92-a419-e84ad5c68d67",
  "attributes": {
    "mobility_demographics_gender": "Male",
    "mobility_demographics_age_group": "18-24",
    "mobility_demographics_night_city": "Bengaluru",
    "mobility_demographics_night_state": "Karnataka",
    "mobility_demographics_night_pincode": "560001",
    "mobility_demographics_sec": "B1",
    "mobility_demographics_device_brand": "OnePlus",
    "mobility_demographics_device_price_range": "15000-25000",
    "mobility_demographics_connection_type": "Prepaid",
    "mobility_interest_technology": "High",
    "media_jiosaavn_preferred_language_1": "English",
    "media_jiosaavn_preferred_genre_1": "Hip-Hop",
    "media_jiocinema_preferred_genre_1": "Sci-Fi",
    "media_jiocinema_subscription_tier": "Free",
    "retail_electronics_purchase_recency_days": 30,
    "retail_fashion_affinity": "Low"
  },
  "domain_count": 3
}
```

> UCP keys are always in English (JSON). A subset of UCP attributes are also injected into the memory bank as `[UCP]`-prefixed entries (see above), making them available to the retrieval subsystem alongside conversation-derived memories.
