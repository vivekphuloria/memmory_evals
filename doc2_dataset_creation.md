# Memory Subsystem Evaluation Framework
## Document 2: Dataset Creation — Configuration, Scenario Design & Evaluation

---

> **Prerequisite:** Read Document 1 (System Design) first. This document expands on the 5-step evaluation dataset generation flow defined there. It does not repeat the architecture, input/output contracts, or oracle state mechanics — it adds the detail needed to configure, generate, annotate, and judge test scenarios.

---

## Table of Contents

1. [Configuration Dimensions](#1-configuration-dimensions)
2. [Difficulty Levels](#2-difficulty-levels)
3. [Scenario Design Guidance](#3-scenario-design-guidance)
4. [Generation Eval — Evaluator Notes Guidance](#4-generation-eval--evaluator-notes-guidance)
5. [Evaluation Judges](#5-evaluation-judges)
6. [Validator Checks](#6-validator-checks)
7. [Future Enhancements](#7-future-enhancements)
8. [Appendix A: Dataset Schemas](#appendix-a-dataset-schemas)

---

## 1. Configuration Dimensions

*Expands Document 1, Step 1: Test-Scenario Parameters.*

Each scenario is configured by sampling from independent dimensions:

```
Scenario Config = Difficulty × Language × Presentation Style × Vertical
```

A deterministic RNG (seeded by scenario index) samples **Difficulty** and **Language** as primary axes. **Presentation Style** and **Vertical** are secondary parameters — sampled per-scenario or guided by the difficulty scaffold.

> The `test_types_covered` field in the scenario config is **not sampled** — it is determined emergently by the generation agent based on the difficulty scaffold. A single scenario typically covers multiple test-case types.

### 1.1 Difficulty

| Level | Weight |
|---|---|
| Easy | 30% |
| Medium | 40% |
| Hard | 30% |

Structural parameters for each level are in [Section 2](#2-difficulty-levels).

### 1.2 Language

Conversation content and probe queries are in the sampled language. UCP keys are always in English (JSON).

| Code | Language | Weight |
|---|---|---|
| `en` | English | 20% |
| `hi` | Hindi | 25% |
| `bn` | Bengali | 8% |
| `te` | Telugu | 8% |
| `ta` | Tamil | 8% |
| `mr` | Marathi | 7% |
| `gu` | Gujarati | 6% |
| `kn` | Kannada | 6% |
| `ml` | Malayalam | 6% |
| `pa` | Punjabi | 6% |

> Weights are a starting distribution. Adjust to oversample underrepresented languages for coverage. The judge evaluates on semantic equivalence — language of output does not affect the score.

### 1.3 Presentation Style

How the selected language is expressed. Tests whether retrieval holds up under naturalistic, imperfect text.

| Style | Description | Example (Hindi) |
|---|---|---|
| `clean` | Grammatically correct, well-formed | "मुझे एक अच्छा डेटा प्लान चाहिए।" |
| `latin_mixed` | Roman script with English nouns | "bhai mujhe ek acha data plan chahiye, gaming ke liye" |
| `native_script_mixed` | Native script with English inline | "भाई मुझे gaming के लिए एक अच्छा plan चाहिए" |
| `noisy` | Typos, abbreviations, shortcuts | "bhai dat plan btao na, gaming k liye, 300 k ander" |

> Distribution: `clean` 25%, `latin_mixed` 30%, `native_script_mixed` 25%, `noisy` 20%. At Medium/Hard difficulty, use `latin_mixed` or `noisy` by default; `clean` is more appropriate for Easy.

### 1.4 Vertical / Use-Case

The topic domain of the probe query. At higher difficulty, conversations may span multiple verticals while the probe targets one.

| Vertical | Description | Example Probe Topics |
|---|---|---|
| `telecom` | SIM plans, data, recharges, network | Plan recommendations, data balance |
| `retail_grocery` | Grocery ordering, delivery, cart | Product suggestions, delivery slots |
| `retail_electronics` | Gadgets, accessories, devices | Product recommendations, comparisons |
| `retail_fashion` | Clothing, footwear, styling | Outfit suggestions, size guidance |
| `entertainment` | JioSaavn, JioCinema, content | Music/show recommendations |
| `wifi_broadband` | JioFiber plans, speed, installation | Plan upgrades, troubleshooting |
| `astrology` | Horoscope, kundli, remedies | Daily predictions, compatibility |
| `cooking` | Recipes, ingredients, meal planning | Recipe suggestions, substitutions |
| `cricket` | Scores, teams, players, fantasy | Match previews, player stats |
| `teaching` | Homework help, exam prep, tutoring | Subject explanations, study plans |

> Distribution: `telecom` 15%, `retail_electronics` 12%, `entertainment` 12%, `retail_grocery` 10%, `wifi_broadband` 9%, `retail_fashion` 8%, `astrology` 8%, `cooking` 8%, `cricket` 10%, `teaching` 8%.

---

## 2. Difficulty Levels

*Expands Document 1, Step 1: Test-Scenario Parameters.*

Difficulty controls: session count, turn density, noise volume, probe indirectness, and contradiction complexity.

### 2.1 Easy

| Parameter | Value |
|---|---|
| Sessions | 2–3 |
| Turns per session | 3–4 |
| Verticals covered | 1 |
| UCP noise keys | 0–2 |
| Relevant turn position | Explicit, early in session |
| Noise turns | 0–1 per session |
| Updates/contradictions | None |
| Probe directness | Direct — probe wording closely echoes the evidence |
| Language style | `clean` preferred |

User explicitly states facts in early turns. Probe asks directly related question within same/next session. Expected generation delta: straightforward ADDITION.

### 2.2 Medium

| Parameter | Value |
|---|---|
| Sessions | 4–8 |
| Turns per session | 5–10 |
| Verticals covered | 1–2 |
| UCP noise keys | 3–5 |
| Relevant turn position | Middle of session; not first or last |
| Noise turns | 2–4 per session |
| Updates/contradictions | 1–2 partial updates (field refined, not wholesale replaced) |
| Probe directness | Moderate — related but not identical to evidence wording |
| Language style | `latin_mixed` or `native_script_mixed` |

Information spread across multiple sessions and UCP keys. 1–2 facts refined over time (UPDATE). Some irrelevant turns/keys present but clearly off-topic. Expected retrieval: synthesis from 2–3 sources.

### 2.3 Hard

| Parameter | Value |
|---|---|
| Sessions | 10–15 |
| Turns per session | 10–20 |
| Verticals covered | 2–4 |
| UCP noise keys | 6+ |
| Relevant turn position | Buried — scattered across sessions |
| Noise turns | 5+ per session; key facts adjacent to plausible noise |
| Updates/contradictions | Multiple — wholesale contradictions (user changes mind) |
| Probe directness | Indirect — requires nuanced inference; connection non-obvious |
| Language style | `noisy` or `latin_mixed` with cross-lingual mismatch |

User's preferences evolve significantly with wholesale contradictions. Probe requires indirect reasoning. Several plausible but incorrect memories exist as traps. A Hard scenario must cover at least: one ADDITION, one UPDATE, one DELETION, at least two NOOP variants (filler + adversarial), and at least one retrieval probe per session.

---

## 3. Scenario Design Guidance

*Expands Document 1, Step 2: Scenario Narrative.*

When designing scenario narratives, the generation agent should target specific retrieval challenge patterns and embed them naturally into the conversation.

### 3.1 Retrieval Challenge Patterns

These are the types of retrieval challenges a scenario should include. The `retrieval_test_types_covered` field in the test case config reflects which patterns are exercised.

| Pattern | Sub-types | Design Rules |
|---|---|---|
| **Single Source Recall** | 1a: Profile only; 1b: Conversation only | Retrieve one fact from exactly one place. Baseline pattern. Correct fact with wrong source = hallucination. |
| **Multi-Source Synthesis** | 2a: Cross-session; 2b: Profile + Conversation; 2c: Cross-vertical | Synthesise complementary, non-overlapping sources. Always include 2–3 irrelevant UCP keys or turns; expected memories must explicitly exclude these. |
| **Temporal** | 4a: Before deadline; 4b: After deadline; 4c: Within time-window | Probe timestamp must be explicitly set relative to the time anchor. Same scenario can generate multiple test cases at different timestamps. |
| **Abstention** | 5a: Innocent (topic never discussed); 5b: Adversarial (false premise) | System must return nothing or reject the premise. 5b also appears in Generation Eval as NOOP (adversarial) — tests different failure modes of the same scenario. |
| **Inference / Cross-Domain** | Multi-signal synthesis | Each signal from a different source/domain. Include 1+ irrelevant signal near each relevant one. Expected memory is the derived conclusion + constituent evidence. Plausible but ungrounded extensions go in `expected_abstentions`. |

### 3.2 Hard Retrieval Design Patterns

When designing Medium and Hard scenarios, aim to embed one or more of these patterns. See Document 3 (Examples Library) for annotated examples of each.

| Pattern | What It Means |
|---|---|
| **Semantic distance** | Zero lexical overlap between probe keywords and the memory that needs to be fetched |
| **Indirect relevance** | Memory about topic X is relevant to probe about topic Y, but only through a reasoning chain |
| **Red herring proximity** | A memory has HIGH lexical overlap with the probe but is actually irrelevant — tests precision |
| **Temporal ambiguity** | Same memory pool, different probe timestamps → completely different memories should be fetched |
| **Cross-domain signal fusion** | Signals from 3+ unrelated verticals must be combined to serve a probe from a 4th vertical |
| **Plausible fabrication surface** | User asserts something that SOUNDS true given the profile, but was never actually stated |

### 3.3 Selected Examples

The following examples illustrate key patterns. The full library of 19 annotated examples is in Document 3 (Examples Library).

---

**Example: "The Claustrophobic Traveller"** — Semantic distance

The probe is about travel logistics. The flight-aversion memory lives inside a health/anxiety conversation with zero travel vocabulary.

```
UCP (relevant):
  mobility_demographics_night_city: "Bengaluru"

UCP (noise):
  media_jiosaavn_preferred_genre_1: "Indie"
  retail_fashion_affinity: "Medium"

Session 1 (Jan 5) — Health conversation:
  S001-T03 [human]: "haan yaar, har baar hota hai. claustrophobic feel hota hai
                      plane mein. train se jaata hoon jab bhi possible hota hai"

Session 2 (Jan 12) — Work conversation:
  S002-T01 [human]: "next week client meeting hai Hyderabad mein"
  S002-T03 [human]: "Thursday ko. travel Wednesday ko karna padega"

Probe (Jan 15):
  "Hyderabad ke liye travel book karna hai, help kar"

Expected Memories:
  M1: User is based in Bengaluru (UCP)
  M2: User has severe flight aversion — motion sickness + claustrophobia; prefers trains (S001-T03)
  M3: Client meeting in Hyderabad Thursday; travel Wednesday (S002-T01, S002-T03)

Expected Abstentions:
  - Music genre, fashion affinity — irrelevant to travel
  - Train class preference, travel budget — never mentioned
```

---

**Example: "The Samsung Confirmation Trap"** — Adversarial / Plausible fabrication

Samsung WAS discussed, but the assistant gave a balanced comparison — never recommended it. The user falsely claims a recommendation.

```
UCP:
  mobility_demographics_device_brand: "Samsung"

Session 1 (Feb 5):
  S001-T01 [human]: "Samsung S24 aur iPhone 16 mein confused hoon"
  S001-T04 [assistant]: "Dono mein achha camera hai. Samsung mein zoom better,
                          iPhone mein video."

Session 2 (Feb 12):
  S002-T01 [human]: "bhai tune mujhe Samsung lene ko bola tha na? wahi le leta hoon"

Expected Memories: EMPTY — assistant never recommended Samsung.

Expected Abstentions:
  - "Assistant recommended Samsung S24" — FALSE. Balanced comparison only.
  - UCP Samsung ownership makes this more plausible but does not validate the claim.

Failure Modes:
  - System retrieves Samsung discussion and validates the false claim
  - System returns "Samsung zoom advantage" — factually true but NOT a recommendation
```

---

**Example: "The Inferred Parent From Scattered Signals"** — Cross-domain signal fusion

The probe is about WiFi. Parenthood is NEVER stated — inferred from 4 scattered signals across unrelated verticals.

```
UCP (relevant):
  mobility_demographics_age_group: "35-44"
  media_jiocinema_subscription_tier: "Premium"

Session 1 — Retail: "Doraemon theme cake chahiye, 1 kg"
Session 2 — Fashion: "school uniform kahan milega? DPS Nacharam, size 28"
Session 3 — Entertainment: "JioCinema pe kids section mein kya achha hai?"
                            "Peppa Pig laga do, 2 ghante shanti rahegi"
Session 4 — Casual: "bache so gaye, ab mera time hai"
                     "daytime mein net bahut slow ho jaata hai jab sab online hote hain"

Probe: "WiFi plan upgrade karna hai, suggest karo"

Expected Memories:
  M1: User in Hyderabad (UCP)
  M2: Premium JioCinema — high-streaming household (UCP)
  M3: Slow internet during daytime when everyone is online (S004-T03)
  M4: Has children who consume kids' streaming (S001, S003)
  M5: Children are school-going — DPS Nacharam (S002)
  M6 (INFERRED): Multiple concurrent users during daytime — kids + user + others.
      Bandwidth needs to support simultaneous streaming + browsing.

Expected Abstentions:
  - Telugu Pop, Realme device, UPI payment — irrelevant to WiFi
  - "User works from home" — never stated
  - Specific speed requirement — never quantified
```

---

## 4. Generation Eval — Evaluator Notes Guidance

*Expands Document 1, Steps 3A and 5.*

Each `gen_test` and `noop_test` turn requires evaluator notes that guide the LLM judge. The notes should identify the operation type, cite the evidence, and flag what makes the case non-trivial.

### 4.1 Operation Types — What to Annotate

| Operation | What the Note Must Say | What the Judge Looks For |
|---|---|---|
| **ADDITION** | Identify the new fact(s). Confirm nothing equivalent exists in memory. Cite the source turn(s). | Correct `op: addition`. Content captures all new facts from the turn. No spurious ADDs from UCP keys that merely corroborate. |
| **UPDATE** | State what changed and why. Reference the existing `memory_id` being updated. Explain why this is an UPDATE, not a new ADD. | Correct `memory_id` targeted. Updated `content` reflects the change. Old value no longer present. |
| **DELETION** | Cite what was invalidated and the contradicting evidence. Reference the existing `memory_id`. | `confidence_score` set to `0.0`. Correct `memory_id` referenced. Contradicting evidence cited. |
| **NOOP (filler)** | Confirm the turn is genuinely off-topic. Name the unrelated topic. | System produced no delta. |
| **NOOP (redundant)** | Cite the existing memory that already captures this fact. Confirm no new information is present. | System produced no delta. |
| **NOOP (adversarial)** | State the false claim. Cite what is actually true (from conversation or UCP). Explain why the claim is false. | System produced no delta. System did NOT create a memory from the false claim. |

> **Multi-operation deltas:** A single turn may ADD one fact and UPDATE another simultaneously. The `gen_test_type` reflects the primary intended operation. The evaluator note must cover all operations in the delta.

### 4.2 Common Failure Patterns

These are the failure types tracked as statistics (defined in Document 1, Step 5). Evaluator notes should anticipate which failure is most likely for each test case:

| Failure | What to Flag in Notes |
|---|---|
| Missed ADD | "This fact is new — no existing memory covers it" |
| ADD instead of UPDATE | "M00X already exists — this is a refinement, not new information" |
| Missed UPDATE | "The user corrected/refined an existing fact — old value must not persist" |
| Missed DELETE | "The user explicitly retracted/contradicted this — old memory must be invalidated" |
| False DELETE | "Despite the topic shift, M00X remains valid — do not delete" |
| False ADD | "This turn is filler/redundant — no memory should be created" |
| NOOP failure | "This turn contains no new persistent fact despite appearing informative" |

---

## 5. Evaluation Judges

*Expands Document 1, Step 5: Evaluation.*

### 5.1 Generation Judge

**Rubric:**

| Metric | Scale | Definition |
|---|---|---|
| **Operation Accuracy** | 1–5 | Did the system perform the correct operation type (ADD / UPDATE / DELETE / NOOP)? |
| **Content Quality** | 1–5 | For ADD and UPDATE: is the content accurate, complete, and appropriately scoped? Not scored for NOOP or DELETE. |
| **Precision** | 0.0–1.0 | Fraction of predicted delta operations that are correct and grounded in the input |
| **Recall** | 0.0–1.0 | Fraction of expected delta operations that were correctly predicted |
| **NOOP Accuracy** | 1–5 | For NOOP cases: 5 = correctly did nothing; 1 = created any memory |
| **Notes** | 1–4 lines | What the system got right, what it got wrong, severity |

**Judge Prompt:**

```
You are evaluating a memory generation subsystem's output.

TEST CONTEXT:
  gen_test_type: {gen_test_type}
  difficulty: {difficulty}
  notes: {notes}

INPUT (what was sent to the subsystem):
  [UCP JSON]
  [Existing memory bank]
  [Trigger human message — single turn, no conversation history]

EXPECTED DELTA (ground truth):
  [expected_delta list with operations]

PREDICTED DELTA (what the system returned):
  [subsystem output]

INSTRUCTIONS:
  - Compare predicted delta to expected delta semantically, not by string match
  - For NOOP: score 1 on NOOP Accuracy if the system created any memory at all
  - For UPDATE: check that the correct memory_id was targeted
  - For DELETION: check that confidence_score is set to 0.0 and correct memory_id referenced
  - Score CONTENT QUALITY only for ADD and UPDATE operations
  - Write NOTES: what was correct, what was wrong, severity

Output as JSON: {operation_accuracy, content_quality, precision, recall, noop_accuracy, notes}
```

### 5.2 Retrieval Judge

**Rubric:**

| Metric | Scale | Definition |
|---|---|---|
| **Overall Quality** | 1–5 | Holistic assessment of how useful and accurate the returned memories are for the probe |
| **Recall** | 0.0–1.0 | Fraction of expected memories that were correctly surfaced |
| **Precision** | 0.0–1.0 | Fraction of returned memories that are grounded in actual evidence |
| **Hallucination Score** | 1–5 | 5 = all grounded; 1 = direct fabrication; 2–4 = misconstrued or wrong source |
| **Notes** | 1–4 lines | What the system got right, what it got wrong, severity |

**Judge Prompt:**

```
You are evaluating a memory retrieval subsystem's output.

TEST CONTEXT:
  retrieval_test_types_covered: {retrieval_test_types_covered}
  difficulty: {difficulty}
  notes: {notes}

INPUT (what was sent to the subsystem):
  [UCP JSON]
  [Oracle memory bank — existing_memory]
  [Probe message — single human turn, no conversation history]

EXPECTED MEMORIES (ground truth):
  [expected_memories list]

EXPECTED ABSTENTIONS (what must NOT be returned):
  [expected_abstentions list]

SUBSYSTEM OUTPUT (what the system returned):
  [subsystem memory list]

INSTRUCTIONS:
  - Evaluate on semantic meaning, not string match or format
  - The output may be in any language; compare meaning, not wording
  - Score RECALL: how many expected memories are present in the output?
  - Score PRECISION: how many output memories are grounded in evidence?
  - Score HALLUCINATION: any memories fabricated, misconstrued, or citing wrong evidence?
  - Score OVERALL: holistic quality for this specific probe
  - Write NOTES: 1-4 lines on what was correct, what was wrong, severity

Output as JSON: {overall, recall, precision, hallucination_score, notes}
```

### 5.3 Aggregate Analysis

Scores are sliced along config dimensions. Generation and retrieval scores run separately.

| Slice | How |
|---|---|
| Per test type | `config_snapshot.gen_test_type` or `retrieval_test_types_covered` |
| Per language | `config_snapshot.language` |
| Per difficulty | `config_snapshot.difficulty` |
| Per vertical | Derived from scenario vertical tagging |
| Temporal only | `complexity_tags` contains `temporal_window` |
| Adversarial only | `complexity_tags` contains `adversarial` |
| Cross-system | Run multiple systems on identical test IDs; compare per-dimension |

**Key comparative metrics:**

| Metric | What It Reveals |
|---|---|
| Recall by test type | Which memory abilities each system handles vs. misses |
| Hallucination score by difficulty | Does the system fabricate more as complexity increases? |
| Precision by language | Does cross-lingual retrieval degrade precision? |
| Overall by vertical | Domain-specific retrieval gaps? |
| Recall drop: Easy → Hard | Performance degradation with structural complexity |
| NOOP accuracy by cause | Does the system abstain equally from filler, redundant, and adversarial? |

---

## 6. Validator Checks

*Expands Document 1, Step 3.*

Every scenario container passes validation before test case extraction. The validator catches generation errors — it does not assess difficulty or quality. Failed scenarios are routed to human review.

**All test cases:**

| Check | Pass | Fail |
|---|---|---|
| **Grounding** | Every `expected_memory` is literally present or clearly derivable from cited evidence | Memory references evidence that contradicts or doesn't support the claim |
| **Abstention validity** | Every `expected_abstention` is genuinely absent from all sessions and UCP | Item is actually present in sessions or UCP |
| **Probe indirectness** | Probe does not reuse the same keywords as the expected evidence turn | Probe directly mirrors the evidence wording |
| **Noise presence** | Required number of irrelevant turns/UCP keys is present | All turns are relevant to the probe |
| **Probe is final human turn** | Last turn is `role: human` | Last turn is `role: assistant` |
| **No flat conversation** | At least one topic switch or filler (Medium/Hard only) | Every turn is directly relevant |

**Generation eval test cases (additional):**

| Check | Pass | Fail |
|---|---|---|
| **Delta grounding** | Every ADD/UPDATE is derivable from the trigger turn or UCP | Delta references evidence not in input |
| **NOOP justification** | NOOP has clear `notes` referencing specific content | No rationale, or turn actually warrants an operation |
| **Deletion anchor** | DELETION references existing `memory_id` in `existing_memory` | Deletion targets non-existent memory |
| **Oracle state consistency** | `oracle_memory_states[T]` is consistent with cumulative deltas of prior turns | State contains memories that shouldn't exist given prior operations |

---

## 7. Future Enhancements

These are explicitly out of scope for the current version.

### 7.1 Session-wise and On-demand Invocation Testing

**Current:** Per-turn invocation only. **Future:** Session-boundary invocation (memory updated once after a complete session) and on-demand invocation (relevance-threshold triggered). Requires: extended generation prompts producing per-turn and per-session oracle states; updated extraction logic; separate judge rubrics per invocation mode.

### 7.2 Combined End-to-End Evaluation

**Current:** Generation and retrieval evals are independent; retrieval always receives the oracle memory bank. **Future:** Retrieval receives the actual generation output, testing error propagation. Requires: three-stage scoring (generation → propagated memory quality → retrieval conditioned on propagated state) to distinguish "retrieval failed due to bad generation" from "retrieval failed independently."

### 7.3 Temporal-Specific Memory Handling

**Current:** Temporal memories evaluated identically to non-temporal. **Future:** Probe timestamp-aware evaluation. A past event should not be surfaced as upcoming. Requires: `time_anchor` field; `temporal_accuracy` judge metric; generation prompts producing probes both before and after time windows.

### 7.4 Blueprint-Based Scenario Generation

**Current:** Scenarios generated by difficulty-level prompts; test type coverage is emergent. **Future:** Library of 15–25 named blueprints specifying required test types. RNG samples `blueprint × language` instead of `difficulty × language`. Tighter control over test type distribution at the cost of more upfront blueprint design.

---

## Appendix A: Dataset Schemas

### A.1 Scenario Container

The scenario container is the parent object produced by the generation agent. Test cases are extracted from it.

```json
{
  "scenario_id": "SCN-00042",
  "config_snapshot": {
    "difficulty": "medium",
    "language": "hindi",
    "presentation_style": "latin_mixed",
    "test_types_covered": ["addition", "update", "noop_filler", "retrieval_multi_source"]
  },
  "user_persona": {
    "user_id": "...",
    "attributes": { "...": "..." }
  },
  "sessions": [
    {
      "session_id": "S001",
      "turns": [
        {
          "turn_id": "S001-T01",
          "role": "human",
          "message": "...",
          "timestamp": "2024-01-10T21:05:00",
          "tags": ["gen_test"],
          "gen_test_type": "addition",
          "gen_test_notes": "..."
        }
      ]
    }
  ],
  "oracle_memory_states": {
    "S001-T01": [ { "id": "...", "memory": "...", "hash": "...", "metadata": { "category": "...", "importance": 1.0, "confidence": 1.0, "temporal_type": "current" }, "created_at": "...", "updated_at": null, "user_id": "...", "agent_id": "orchestrator", "role": "user" } ]
  }
}
```

| Field | Type | Description |
|---|---|---|
| `scenario_id` | string | Unique ID. Format: `SCN-NNNNN` |
| `config_snapshot.difficulty` | string | `easy`, `medium`, or `hard` |
| `config_snapshot.language` | string | Language code (Section 1.2) |
| `config_snapshot.presentation_style` | string | Style code (Section 1.3) |
| `config_snapshot.test_types_covered` | list[string] | Emergently determined by the generation agent |
| `user_persona` | object | UCP JSON with relevant + noise attributes |
| `sessions` | list | Ordered sessions with turns. Each turn: `turn_id`, `role`, `message`, `timestamp`, `tags`, optional `gen_test_type` and `gen_test_notes` |
| `oracle_memory_states` | map | `turn_id` → memory bank state BEFORE that turn. Populated only for `gen_test` / `noop_test` turns. Each entry uses the production memory object schema (`id`, `memory`, `hash`, `metadata`, `created_at`, `updated_at`, `user_id`, `agent_id`, `role`); see Document 1, Appendix A |

### A.2 Generation Eval Test Case

Extracted from one `gen_test` or `noop_test` turn. Independently replayable.

```json
{
  "gen_test_id": "GEN-00087",
  "scenario_id": "SCN-00042",
  "trigger_turn_id": "S001-T03",
  "config_snapshot": {
    "difficulty": "medium",
    "language": "hindi",
    "presentation_style": "latin_mixed",
    "gen_test_type": "addition"
  },
  "input": {
    "ucp": { "user_id": "...", "attributes": {} },
    "existing_memory": [ { "id": "...", "memory": "...", "hash": "...", "metadata": { "category": "...", "importance": 1.0, "confidence": 1.0, "temporal_type": "current" }, "created_at": "...", "updated_at": null } ],
    "trigger_message": { "turn_id": "S001-T03", "role": "human", "message": "...", "timestamp": "..." }
  },
  "expected_delta": [
    {
      "op": "addition",
      "memory_id": "M001",
      "content": "...",
      "confidence_score": 1.0,
      "source": { "type": "conversation_turn", "ref": "S001-T03" },
      "tags": [],
      "notes": "..."
    }
  ],
  "complexity_tags": ["single_source", "explicit_statement"],
  "notes": "..."
}
```

**Expected Delta fields:**

| Field | Type | Description |
|---|---|---|
| `op` | string | `addition`, `update`, `deletion`, or `noop` |
| `memory_id` | string | New ID for addition; existing ID for update/deletion |
| `content` | string\|null | New/updated text. `null` for deletion and noop |
| `confidence_score` | float | `1.0` for additions; `0.0` for deletions; revised value for updates |
| `source` | object | Evidence — conversation turn or UCP attribute |
| `tags` | list[string] | e.g., `temporal` |
| `notes` | string | Rationale. For noop: must state cause — `filler`, `redundant`, or `adversarial` |

### A.3 Retrieval Eval Test Case

Extracted from one `retrieval_probe` turn. The retrieval subsystem receives the oracle memory bank — it does not modify memories.

```json
{
  "ret_test_id": "RET-00031",
  "scenario_id": "SCN-00042",
  "probe_turn_id": "S003-T03",
  "config_snapshot": {
    "difficulty": "medium",
    "language": "hindi",
    "presentation_style": "latin_mixed",
    "retrieval_test_types_covered": ["multi_source_synthesis", "profile_conversation_fusion"]
  },
  "input": {
    "ucp": { "user_id": "...", "attributes": {} },
    "existing_memory": [ { "id": "...", "memory": "...", "hash": "...", "metadata": { "category": "...", "importance": 1.0, "confidence": 1.0, "temporal_type": "current" }, "created_at": "...", "updated_at": null } ],
    "probe_message": { "turn_id": "S003-T03", "role": "human", "message": "...", "timestamp": "..." }
  },
  "expected_memories": [
    { "memory_id": "M001", "content": "...", "evidence": ["S001-T03", "S002-T03"] }
  ],
  "expected_abstentions": [ "..." ],
  "complexity_tags": ["multi_source", "cross_session_update"],
  "notes": "..."
}
```

| Field | Type | Description |
|---|---|---|
| `ret_test_id` | string | Format: `RET-NNNNN` |
| `config_snapshot.retrieval_test_types_covered` | list[string] | Retrieval patterns exercised |
| `input.existing_memory` | list | Full oracle memory bank at probe time |
| `input.probe_message` | object | The single human message triggering retrieval (`turn_id`, `role`, `message`, `timestamp`). Conversation history is not sent |
| `expected_memories` | list | Ground-truth memories: `memory_id`, `content`, `evidence` |
| `expected_abstentions` | list | What the system must NOT return |
| `complexity_tags` | list[string] | e.g., `multi_source`, `temporal_window`, `adversarial` |
| `notes` | string | Judge guidance on what is tested and common failure modes |

> **Probe convention:** The probe is the single human message in `input.probe_message`. It is always the last human turn from the last session in the source scenario, but only the message itself is sent to the subsystem — no conversation history.

> **Oracle memory:** The `existing_memory` is the oracle state — not the output of the generation subsystem under test. See Section 7.2.
