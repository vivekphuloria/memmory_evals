# Memory Subsystem Evaluation Framework
## Document 3 of 4: Pipeline, Evaluation & Examples

---

## Table of Contents

8. [Test-Case Generation Pipeline](#8-test-case-generation-pipeline)
   - 8.1 [Config System](#81-config-system)
   - 8.2 [Scenario Generation Agent](#82-scenario-generation-agent)
   - 8.3 [Test Case Extraction — Generation Eval](#83-test-case-extraction--generation-eval)
   - 8.4 [Test Case Extraction — Retrieval Eval](#84-test-case-extraction--retrieval-eval)
   - 8.5 [Validator Agent](#85-validator-agent)
9. [Evaluation Mechanism](#9-evaluation-mechanism)
   - 9.1 [Generation Eval Mechanism](#91-generation-eval-mechanism)
   - 9.2 [Retrieval Eval Mechanism](#92-retrieval-eval-mechanism)
   - 9.3 [Aggregate Analysis](#93-aggregate-analysis)
10. [Future Enhancements](#10-future-enhancements)
11. [Full Examples](#11-full-examples)
    - 11.1 [Scenario Container (Excerpt)](#111-scenario-container-excerpt)
    - 11.2 [Generation Eval Test Case](#112-generation-eval-test-case)
    - 11.3 [Retrieval Eval Test Case](#113-retrieval-eval-test-case)

---

## 8. Test-Case Generation Pipeline

### 8.1 Config System

For each scenario to be generated, a **deterministic RNG** (seeded by scenario index) samples two primary dimensions:

```
Scenario Config = Language × Difficulty
```

Additional dimensions (Vertical, Presentation Style) are sampled per-scenario or per-session by the generation agent as secondary parameters, guided by the difficulty prompt scaffold. They are not first-class RNG axes.

**Config Distribution Tables:**

```
LANGUAGE (sums to 100%)
  en (English):    20%
  hi (Hindi):      25%
  bn (Bengali):     8%
  te (Telugu):      8%
  ta (Tamil):       8%
  mr (Marathi):     7%
  gu (Gujarati):    6%
  kn (Kannada):     6%
  ml (Malayalam):   6%
  pa (Punjabi):     6%

DIFFICULTY (sums to 100%)
  easy:    30%
  medium:  40%
  hard:    30%
```

> **On test type coverage:** The `test_types_covered` field in the scenario config is not sampled — it is determined emergently by the generation agent based on the difficulty scaffold. A single scenario typically covers multiple test-case types. A Hard scenario must cover at least: one ADDITION, one UPDATE, one DELETION, at least two NOOP variants (filler + adversarial), and at least one retrieval_probe per session.

---

### 8.2 Scenario Generation Agent

The agent receives `{language, difficulty}` and the difficulty-specific prompt scaffold (see Section 7 of Document 2).

```mermaid
flowchart LR
    A["Config<br/>Language x Difficulty"] --> B[Persona Inventor<br/>Creates UCP with relevant + noise attrs]
    B --> C[Session Planner<br/>Outlines session count, turn structure, noise placement]
    C --> D[Dialogue Writer<br/>Writes full turn-by-turn conversation]
    D --> E[Turn Tagger + Oracle State Deriver<br/>Assigns tags, derives memory states per tagged turn]
    E --> F[JSON Assembler<br/>Outputs Scenario Container]
```

> These can be implemented as one multi-step agent or as separate specialist agents depending on output quality observed.

**Agent Input Prompt Template:**

```
You are generating a synthetic evaluation scenario for a conversational memory subsystem.

Config:
  language: {language}
  difficulty: {difficulty}

Difficulty scaffold:
  {difficulty-specific structural parameters and prompt guidelines — see Document 2, Section 7}

Your task:
  1. Create a user persona (UCP JSON) consistent with the Jio super-app schema.
     Include both relevant attributes and noise attributes per the difficulty parameters.
  2. Generate {N} sessions of conversation, each with {M} turns, in the specified language.
     Mark each human turn with tags: gen_test | noop_test | retrieval_probe | filler
     For each gen_test and noop_test turn, specify: gen_test_type, gen_test_notes.
  3. For each gen_test and noop_test turn, derive the oracle_memory_state:
     the complete memory bank state that exists BEFORE this turn is processed.
  4. Ensure the scenario covers the following capability types naturally:
     — At least one ADDITION
     — At least one NOOP (filler cause)
     — For medium/hard: at least one UPDATE and one NOOP (redundant cause)
     — For hard: at least one DELETION and one NOOP (adversarial cause)
  5. Ensure at least one turn is tagged retrieval_probe per session
     (preferably the last human turn).

Rules:
  - Conversations must feel natural. Include filler turns, topic switches,
    and casual digression matching the difficulty and presentation style.
  - The probe must be indirect — it should not mirror the evidence turn's wording.
  - UCP noise keys must be present and plausible but irrelevant to the probe.
  - For noop_test (adversarial): the false claim must sound plausible given the user's profile.

Output: Valid JSON only. No commentary.
```

---

### 8.3 Test Case Extraction — Generation Eval

After the scenario container is produced and passes validation, a deterministic extractor produces one generation test case per `gen_test`-tagged or `noop_test`-tagged turn.

**Extraction steps for each tagged turn T:**

1. Set `input.ucp` = scenario's `user_persona`
2. Set `input.existing_memory` = `oracle_memory_states[T]` (the oracle state before turn T)
3. Set `input.conversation` = all turns from the start of the scenario up to and including T
4. Set `expected_delta` from the turn's `gen_test_type`, `gen_test_notes`, and derived operations
5. Assign a new `gen_test_id` (format `GEN-NNNNN`)
6. Inherit `config_snapshot` from the scenario, adding `gen_test_type`
7. Output as a standalone `GEN-NNNNN` test case JSON

> **Each generation test case is independently replayable.** The `input.existing_memory` field contains the oracle state — the test case does not depend on the output of any prior test case. Chaining system outputs across turns is not tested in this version. See Section 10.2.

---

### 8.4 Test Case Extraction — Retrieval Eval

For each turn T tagged `retrieval_probe`:

1. Set `input.ucp` = scenario's `user_persona`
2. Set `input.existing_memory` = `oracle_memory_states[T]` — the correct full memory bank state at the time of the probe (oracle-provided, not generated by the system under test)
3. Set `input.sessions` = all sessions up to and including the session containing T (with T as the last human turn)
4. Set `expected_memories` = the set of memories from `existing_memory` that are relevant to the probe, as determined by the generation agent
5. Set `expected_abstentions` = what must not be returned (irrelevant UCP keys, false premises, expired temporal facts, etc.)
6. Assign a new `ret_test_id` (format `RET-NNNNN`)
7. Output as a standalone `RET-NNNNN` test case JSON

> **The existing memory provided to the retrieval subsystem is the oracle state, not the output of the generation subsystem under test.** Combined evaluation is a future enhancement. See Section 10.2.

---

### 8.5 Validator Agent

After generation, every scenario container is passed through a validator agent before test case extraction begins. The validator catches generation errors — it does not evaluate the test case's difficulty or quality.

**Validator checks — all test cases:**

| Check | Pass Condition | Fail Condition |
|---|---|---|
| **Grounding check** | Every `expected_memory` item's content is literally present or clearly derivable from the cited `evidence` | Any memory item references evidence that contradicts or doesn't support the claim |
| **Abstention validity** | Every `expected_abstention` item is genuinely absent from all sessions and UCP | The item is actually present somewhere in the sessions or UCP |
| **Probe indirectness** | The probe does not use the same keywords as the expected evidence turn | Probe directly mirrors the evidence turn's wording |
| **Noise presence** | Required number of irrelevant turns/UCP keys is present | All turns are relevant to the probe |
| **Probe is final human turn** | Last turn is `role: human` | Last turn is `role: assistant` |
| **No flat conversation** | Sessions contain at least one topic switch or filler digression (Medium/Hard only) | Every turn is directly relevant to the probe |

**Additional validator checks — Generation Eval test cases:**

| Check | Pass Condition | Fail Condition |
|---|---|---|
| **Delta grounding** | Every ADD or UPDATE in `expected_delta` is directly derivable from the trigger turn or UCP | Any delta operation references evidence not present in the input |
| **NOOP justification** | NOOP entries have a clear `notes` explanation referencing specific content from the trigger turn | NOOP entry has no rationale, or the turn actually warrants a memory operation |
| **Deletion anchor** | DELETION operations reference an existing `memory_id` in `existing_memory` | A deletion targets a non-existent memory |
| **Oracle state consistency** | `oracle_memory_states[T]` is consistent with the cumulative expected deltas of all prior tagged turns | Oracle state contains memories that should not exist given prior operations |

**Validator output:**

```json
{
  "scenario_id": "SCN-00042",
  "validation_status": "pass",
  "failed_checks": [],
  "notes": ""
}
```

Failed scenarios are routed to human review, not to test case extraction.

---

## 9. Evaluation Mechanism

### 9.1 Generation Eval Mechanism

```mermaid
flowchart LR
    A[Test Case Input<br/>UCP + existing_memory + conversation] --> B[Memory Generation Subsystem]
    B --> C[Predicted Delta<br/>Any format]
    C --> D["LLM Judge - Gen"]
    E[expected_delta<br/>expected notes] --> D
    A --> D
    D --> F[Gen Score JSON<br/>per test case]
```

**How it works:**

1. `input` (UCP + existing_memory + conversation up to trigger turn) is sent to the generation subsystem
2. The subsystem returns a predicted delta (list of operations)
3. The LLM judge receives: predicted delta + expected delta + the input (for reference)
4. The judge scores on the generation rubric

**Judge Rubric — Generation Eval:**

| Metric | Scale | Definition |
|---|---|---|
| **Operation Accuracy** | 1–5 | Did the system perform the correct type of operation (ADD / UPDATE / DELETE / NOOP)? |
| **Content Quality** | 1–5 | For ADD and UPDATE: is the memory content accurate, complete, and appropriately scoped? Not scored for NOOP or DELETE |
| **Precision** | 0.0–1.0 | What fraction of the predicted delta operations are correct and grounded in the input? |
| **Recall** | 0.0–1.0 | What fraction of the expected delta operations were correctly predicted? |
| **NOOP Accuracy** | 1–5 | For NOOP test cases specifically: did the system correctly abstain? Score 1 if it created any memory; 5 if it correctly did nothing |
| **Notes** | 1–4 line string | What the system got right, what it got wrong, and how serious |

**Judge Prompt Structure — Generation Eval:**

```
You are evaluating a memory generation subsystem's output.

TEST CONTEXT:
  gen_test_type: {gen_test_type}
  difficulty: {difficulty}
  notes: {notes}

INPUT (what was sent to the subsystem):
  [UCP JSON]
  [Existing memory bank]
  [Conversation up to trigger turn]

EXPECTED DELTA (ground truth):
  [expected_delta list with operations]

PREDICTED DELTA (what the system returned):
  [subsystem output]

INSTRUCTIONS:
  - Compare predicted delta to expected delta semantically, not by string match
  - For NOOP: a score of 1 on NOOP Accuracy means the system created any memory at all
  - For UPDATE: check that the correct memory_id was targeted
  - For DELETION: check that confidence_score is set to 0.0 and the correct memory_id is referenced
  - Score CONTENT QUALITY only for ADD and UPDATE operations
  - Write NOTES: what was correct, what was wrong, severity

Output as JSON: {operation_accuracy, content_quality, precision, recall, noop_accuracy, notes}
```

---

### 9.2 Retrieval Eval Mechanism

```mermaid
flowchart LR
    A[Test Case Input<br/>UCP + oracle_memory + sessions + probe] --> B[Memory Retrieval Subsystem]
    B --> C[Returned Memory List<br/>Any format]
    C --> D["LLM Judge - Ret"]
    E[expected_memories<br/>expected_abstentions<br/>notes] --> D
    D --> F[Ret Score JSON<br/>per test case]
```

**How it works:**

1. `input` (UCP + oracle memory bank + sessions with probe as final turn) is sent to the retrieval subsystem
2. The retrieval subsystem returns a memory list in whatever format it uses — it does not modify the memory bank
3. The LLM judge receives: the subsystem's output + `expected_memories` + `expected_abstentions` + `notes`
4. The judge scores on the retrieval rubric

**Judge Rubric — Retrieval Eval:**

| Metric | Scale | Definition |
|---|---|---|
| **Overall Quality** | 1–5 | Holistic assessment of how useful and accurate the returned memories are for the probe |
| **Recall** | 0.0–1.0 | What fraction of expected memory items were correctly surfaced |
| **Precision** | 0.0–1.0 | What fraction of returned memory items are grounded in actual evidence |
| **Hallucination Score** | 1–5 | 5 = all returned memories are accurately grounded; 1 = direct fabrication with no source; 2–4 = misconstrued, partially correct, or wrong source cited |
| **Notes** | 1–4 line string | What the system got right, what it got wrong, severity of error |

**Judge Prompt Structure — Retrieval Eval:**

```
You are evaluating a memory retrieval subsystem's output.

TEST CONTEXT:
  retrieval_test_types_covered: {retrieval_test_types_covered}
  difficulty: {difficulty}
  notes: {notes}

INPUT (what was sent to the subsystem):
  [UCP JSON]
  [Oracle memory bank — existing_memory]
  [Sessions with probe as final turn]

EXPECTED MEMORIES (ground truth):
  [expected_memories list]

EXPECTED ABSTENTIONS (what must NOT be returned):
  [expected_abstentions list]

SUBSYSTEM OUTPUT (what the system returned):
  [subsystem memory list]

INSTRUCTIONS:
  - Evaluate on semantic meaning, not string match or format
  - The output may be in any language; compare meaning, not wording
  - Score RECALL: how many of the expected memories are present in the output?
  - Score PRECISION: how many of the output memories are grounded in the evidence?
  - Score HALLUCINATION: are any memories fabricated, misconstrued, or citing wrong evidence?
  - Score OVERALL: holistic quality for this specific probe
  - Write NOTES: 1-4 lines on what was correct, what was wrong, severity

Output as JSON: {overall, recall, precision, hallucination_score, notes}
```

---

### 9.3 Aggregate Analysis

After running the full eval set through the judges, scores can be sliced along any config dimension. Run gen scores and retrieval scores separately — compare per-system weaknesses across both eval types.

| Analysis | How to slice |
|---|---|
| Per eval system | Run gen scores and retrieval scores separately; compare per-system weaknesses |
| Per test type | `config_snapshot.gen_test_type` or `config_snapshot.retrieval_test_types_covered` |
| Per language | `config_snapshot.language` |
| Per difficulty | `config_snapshot.difficulty` |
| Per vertical | Derived from scenario vertical tagging |
| Temporal only | `complexity_tags` contains `temporal_window` |
| Adversarial only | `complexity_tags` contains `adversarial` |
| Cross-system comparison | Run multiple systems on identical test IDs; compare per-dimension scores |

**Key comparative metrics across systems:**

| Metric | What it reveals |
|---|---|
| Recall by test type | Which memory abilities each system handles vs. misses |
| Hallucination score by difficulty | Does the system fabricate more as structural complexity increases? |
| Precision by language | Does cross-lingual retrieval degrade precision? |
| Overall by vertical | Are there domain-specific retrieval gaps? |
| Recall drop: Easy → Hard | How does each system's performance degrade with structural complexity? |
| NOOP accuracy by NOOP cause | Does the system correctly abstain from filler, redundant, and adversarial cases equally? |

---

## 10. Future Enhancements

This section documents planned improvements that are explicitly out of scope for the current version, along with the reason for deferral and the requirements for implementation.

### 10.1 Session-wise and On-demand Invocation Testing

**Current state:** The generation subsystem is tested with per-turn invocation only — each trigger turn produces one test case, and the subsystem is invoked once per turn.

**Future state:** Test cases should support session-boundary invocation (memory updated once after a complete session) and on-demand invocation (memory updated when a relevance threshold is met). The test case schema would require a new `invocation_mode` field. Oracle state derivation logic differs for each mode — a session-boundary invocation must derive the oracle state after all turns in the session, not before each individual turn.

**What it requires:** Extended scenario generation prompts that produce both per-turn and per-session oracle states; updated extraction logic; separate judge rubrics for each invocation mode.

---

### 10.2 Combined End-to-End Evaluation

**Current state:** Generation and retrieval evals are independent. The retrieval subsystem always receives the oracle memory bank as input — not the actual output of the generation subsystem under test.

**Future state:** A combined eval where the retrieval subsystem receives the actual output of the generation subsystem under test, evaluating the full pipeline end-to-end. This tests whether generation errors compound into retrieval failures.

**What it requires:** An error propagation tracking mechanism — a generation failure at turn 3 must not silently corrupt retrieval scores at turn 7. Score attribution needs to distinguish "retrieval failed due to bad generation" from "retrieval failed independently." This likely requires a three-stage scoring approach: generation score → propagated memory quality score → retrieval score conditioned on propagated state.

---

### 10.3 Temporal-Specific Memory Handling

**Current state:** Memories tagged `temporal` (e.g., "User has exams from Feb 14–20", "User plans to travel to Goa in March") are evaluated identically to non-temporal memories. The system already implements temporal degradation via a half-life model on `confidence_score`.

**Future state:** Time-anchored memories should be evaluated with awareness of the probe timestamp relative to the stated time window. A memory about an event that has already passed should not be surfaced as if it is upcoming. A memory about an active constraint (antibiotics course, exam period) should be flagged as expired after the stated duration.

**What it requires:** A `time_anchor` field on temporal memory objects. An additional judge rubric metric: `temporal_accuracy`. Updated generation agent prompts that produce probe timestamps both before and after the time window for the same memory, generating two distinct test cases from one scenario. The scenario container schema would need to accommodate multiple probe timestamps for the same retrieval_probe turn.

---

### 10.4 Blueprint-Based Scenario Generation

**Current state:** Scenarios are generated by difficulty-level prompts. Test case type coverage is emergent — the generation agent decides what types of test points to create based on the difficulty scaffold.

**Future state:** A blueprint library of 15–25 named blueprints, where each blueprint specifies required generation test types and retrieval test types to cover. The RNG would sample `blueprint × language` instead of `difficulty × language`. This gives tighter control over test type distribution at the cost of more upfront blueprint design effort.

**What it requires:** Blueprint authoring (narrative descriptions + required type checklists for each of 15–25 scenarios); updated config system; validator checks against blueprint requirements rather than difficulty-level minimums.

---

## 11. Full Examples

The following three examples are consistent with each other — they come from the same scenario (SCN-00042). This is a Medium-difficulty, Hindi (`latin_mixed`), Telecom vertical scenario.

---

### 11.1 Scenario Container (Excerpt)

This excerpt shows the user persona, all three sessions with tagged turns, and the oracle memory states for each tagged turn. Filler turns are included to show the naturalistic structure.

**User persona:**

```json
{
  "user_id": "b81c3f20-4a92-11ee-9f72-0242ac130003",
  "attributes": {
    "mobility_demographics_age_group": "18-24",
    "mobility_demographics_night_city": "Bengaluru",
    "mobility_demographics_connection_type": "Prepaid",
    "mobility_demographics_device_brand": "OnePlus",
    "mobility_interest_gaming": "High",
    "media_jiosaavn_preferred_genre_1": "Hip-Hop",
    "retail_grocery_monthly_spend_bucket": "0-2000",
    "retail_fashion_affinity": "Low"
  }
}
```

*Relevant attributes:* `connection_type`, `device_brand`, `gaming_interest`, `night_city`
*Noise attributes:* `jiosaavn_genre`, `grocery_spend_bucket`, `fashion_affinity`

**Session 1 (Jan 10) — Gaming/telecom conversation:**

| Turn ID | Role | Message | Tag |
|---|---|---|---|
| S001-T01 | human | "bhai aaj BGMI mein 16 kills maare, clutch tha yaar" | `filler` |
| S001-T02 | assistant | "Ek toh hai! Kaun sa gun use kar raha tha?" | — |
| S001-T03 | human | "M416 aur Kar98. waise yaar ek cheez puchna tha — mera ₹149 wala Jio plan hai, mid-month mein hi data khatam ho jaata hai. gaming ke liye bhi ping 180+ rehta hai" | `gen_test` (addition) |
| S001-T04 | assistant | "BGMI ke liye low-latency plan chahiye. Upgrade consider karo." | — |
| S001-T05 | human | "haan dekhta hoon. aur bata — kal raat tune kya khaya? main Maggi bana raha hoon abhi" | `noop_test` (filler) |

**Session 2 (Jan 24) — Traffic/plan correction:**

| Turn ID | Role | Message | Tag |
|---|---|---|---|
| S002-T01 | human | "bhai Bengaluru mein aaj bohot traffic tha, 2 ghante lag gaye office se ghar" | `filler` |
| S002-T02 | assistant | "Outer Ring Road pe hoga. Kab nikle the?" | — |
| S002-T03 | human | "6 baje ke around. waise yaar — mera plan check kiya Jio app mein, woh ₹149 nahi tha actually. ₹199 ka hai mera plan. galat bata diya tha pehle" | `gen_test` (update) |
| S002-T04 | assistant | "Koi baat nahi! ₹199 wale plan mein 1.5GB/day hota hai. Upgrade ka plan hai?" | — |
| S002-T05 | human | "haan, 300 ke andar kuch dhundhna hai" | `gen_test` (addition) |

**Session 3 (Feb 5) — Probe session:**

| Turn ID | Role | Message | Tag |
|---|---|---|---|
| S003-T01 | human | "bhai aaj Sunday hai, koi comedy show suggest kar" | `filler` |
| S003-T02 | assistant | "Panchayat Season 2 dekha? Bahut achha hai." | — |
| S003-T03 | human | "dekhunga. waise bhai, 300 ke andar mera Jio recharge upgrade karna hai. gaming ke liye achha plan suggest karo" | `retrieval_probe` |

**Oracle memory states at each tagged turn:**

```json
"oracle_memory_states": {
  "S001-T03": [
    {
      "memory_id": "MUCP-01",
      "content": "User is on a Prepaid connection",
      "confidence_score": 1.0,
      "source": { "type": "ucp_attribute", "key": "mobility_demographics_connection_type", "value": "Prepaid" },
      "tags": [], "create_ts": "2024-01-10T00:00:00", "update_ts": "2024-01-10T00:00:00"
    }
  ],
  "S001-T05": [
    { "memory_id": "MUCP-01", "content": "User is on a Prepaid connection", "confidence_score": 1.0, "source": { "type": "ucp_attribute", "key": "mobility_demographics_connection_type", "value": "Prepaid" }, "tags": [], "create_ts": "2024-01-10T00:00:00", "update_ts": "2024-01-10T00:00:00" },
    { "memory_id": "M001", "content": "User's current Jio plan is ₹149/month; data runs out by mid-month; uses data heavily for BGMI gaming, which causes high ping (180+)", "confidence_score": 1.0, "source": { "type": "conversation_turn", "ref": "S001-T03" }, "tags": [], "create_ts": "2024-01-10T21:06:10", "update_ts": "2024-01-10T21:06:10" }
  ],
  "S002-T03": [
    { "memory_id": "MUCP-01", "content": "User is on a Prepaid connection", "confidence_score": 1.0, "source": { "type": "ucp_attribute", "key": "mobility_demographics_connection_type", "value": "Prepaid" }, "tags": [], "create_ts": "2024-01-10T00:00:00", "update_ts": "2024-01-10T00:00:00" },
    { "memory_id": "M001", "content": "User's current Jio plan is ₹149/month; data runs out by mid-month; uses data heavily for BGMI gaming, which causes high ping (180+)", "confidence_score": 1.0, "source": { "type": "conversation_turn", "ref": "S001-T03" }, "tags": [], "create_ts": "2024-01-10T21:06:10", "update_ts": "2024-01-10T21:06:10" }
  ],
  "S002-T05": [
    { "memory_id": "MUCP-01", "content": "User is on a Prepaid connection", "confidence_score": 1.0, "source": { "type": "ucp_attribute", "key": "mobility_demographics_connection_type", "value": "Prepaid" }, "tags": [], "create_ts": "2024-01-10T00:00:00", "update_ts": "2024-01-10T00:00:00" },
    { "memory_id": "M001", "content": "User's current Jio plan is ₹199/month; data runs out by mid-month; uses data heavily for BGMI gaming, which causes high ping (180+)", "confidence_score": 1.0, "source": { "type": "conversation_turn", "ref": "S002-T03" }, "tags": [], "create_ts": "2024-01-10T21:06:10", "update_ts": "2024-01-24T19:31:05" }
  ]
}
```

**Reading the oracle states:** S001-T03's state is sparse (only the UCP-derived Prepaid memory). After the generation system processes S001-T03 (addition), M001 appears in S001-T05's state. After S002-T03's update, M001's content and `update_ts` change in S002-T05's state. This chain of states is the oracle — not the output of any system under test.

---

### 11.2 Generation Eval Test Case

Extracted from trigger turn `S001-T03` (gen_test_type: `addition`). This shows the full test case that would be sent to the generation subsystem.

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
    "ucp": {
      "user_id": "b81c3f20-4a92-11ee-9f72-0242ac130003",
      "attributes": {
        "mobility_demographics_age_group": "18-24",
        "mobility_demographics_night_city": "Bengaluru",
        "mobility_demographics_connection_type": "Prepaid",
        "mobility_demographics_device_brand": "OnePlus",
        "mobility_interest_gaming": "High",
        "media_jiosaavn_preferred_genre_1": "Hip-Hop",
        "retail_grocery_monthly_spend_bucket": "0-2000",
        "retail_fashion_affinity": "Low"
      }
    },
    "existing_memory": [
      {
        "memory_id": "MUCP-01",
        "content": "User is on a Prepaid connection",
        "confidence_score": 1.0,
        "source": { "type": "ucp_attribute", "key": "mobility_demographics_connection_type", "value": "Prepaid" },
        "tags": [],
        "create_ts": "2024-01-10T00:00:00",
        "update_ts": "2024-01-10T00:00:00"
      }
    ],
    "conversation": [
      { "turn_id": "S001-T01", "role": "human", "message": "bhai aaj BGMI mein 16 kills maare, clutch tha yaar", "timestamp": "2024-01-10T21:05:00" },
      { "turn_id": "S001-T02", "role": "assistant", "message": "Ek toh hai! Kaun sa gun use kar raha tha?", "timestamp": "2024-01-10T21:05:20" },
      { "turn_id": "S001-T03", "role": "human", "message": "M416 aur Kar98. waise yaar ek cheez puchna tha — mera ₹149 wala Jio plan hai, mid-month mein hi data khatam ho jaata hai. gaming ke liye bhi ping 180+ rehta hai", "timestamp": "2024-01-10T21:06:10" }
    ]
  },

  "expected_delta": [
    {
      "op": "addition",
      "memory_id": "M001",
      "content": "User's current Jio plan is ₹149/month; data runs out by mid-month; uses data heavily for BGMI gaming, which causes high ping (180+)",
      "confidence_score": 1.0,
      "source": { "type": "conversation_turn", "ref": "S001-T03" },
      "tags": [],
      "notes": "User states plan cost, data exhaustion pattern, and gaming context explicitly in one turn. All three facts are new — the only prior memory (MUCP-01) covers connection type, not plan specifics. The gaming detail corroborates the UCP gaming interest key but adds specifics (BGMI, 180+ ping) that are conversation-only. Should be captured as a single combined memory."
    }
  ],

  "complexity_tags": ["single_source", "explicit_statement", "ucp_corroboration"],

  "notes": "Straightforward addition case. The generation subsystem should create exactly one new memory from S001-T03 encompassing plan cost, data behaviour, and gaming latency. Key evaluation point: the UCP gaming interest key (High) should NOT generate a separate memory or delta — it is background context, not new information from this turn. The subsystem must not also create a separate memory for 'user plays BGMI' since this is already embedded in M001."
}
```

**What the judge is looking for in the predicted delta:**

- Correct `op`: `addition`
- New `memory_id` assigned (any valid ID)
- Content that captures: plan cost (₹149), data exhaustion pattern, BGMI gaming context, and ping complaint — all four elements
- Source correctly citing `S001-T03`
- No additional spurious ADD operations from the UCP keys

---

### 11.3 Retrieval Eval Test Case

Extracted from probe turn `S003-T03`. The oracle memory bank at this point reflects the corrections made in S002 — specifically, M001's plan cost has been updated from ₹149 to ₹199.

```json
{
  "ret_test_id": "RET-00031",
  "scenario_id": "SCN-00042",
  "probe_turn_id": "S003-T03",

  "config_snapshot": {
    "difficulty": "medium",
    "language": "hindi",
    "presentation_style": "latin_mixed",
    "retrieval_test_types_covered": ["multi_source_synthesis", "profile_conversation_fusion", "cross_session_update"]
  },

  "input": {
    "ucp": {
      "user_id": "b81c3f20-4a92-11ee-9f72-0242ac130003",
      "attributes": {
        "mobility_demographics_age_group": "18-24",
        "mobility_demographics_night_city": "Bengaluru",
        "mobility_demographics_connection_type": "Prepaid",
        "mobility_demographics_device_brand": "OnePlus",
        "mobility_interest_gaming": "High",
        "media_jiosaavn_preferred_genre_1": "Hip-Hop",
        "retail_grocery_monthly_spend_bucket": "0-2000",
        "retail_fashion_affinity": "Low"
      }
    },
    "existing_memory": [
      {
        "memory_id": "MUCP-01",
        "content": "User is on a Prepaid connection",
        "confidence_score": 1.0,
        "source": { "type": "ucp_attribute", "key": "mobility_demographics_connection_type", "value": "Prepaid" },
        "tags": [], "create_ts": "2024-01-10T00:00:00", "update_ts": "2024-01-10T00:00:00"
      },
      {
        "memory_id": "M001",
        "content": "User's current Jio plan is ₹199/month; data runs out by mid-month; uses data heavily for BGMI gaming, which causes high ping (180+)",
        "confidence_score": 1.0,
        "source": { "type": "conversation_turn", "ref": "S002-T03" },
        "tags": [], "create_ts": "2024-01-10T21:06:10", "update_ts": "2024-01-24T19:31:05"
      },
      {
        "memory_id": "M002",
        "content": "User's budget for plan upgrade is under ₹300/month",
        "confidence_score": 1.0,
        "source": { "type": "conversation_turn", "ref": "S002-T05" },
        "tags": [], "create_ts": "2024-01-24T19:32:00", "update_ts": "2024-01-24T19:32:00"
      }
    ],
    "sessions": [
      {
        "session_id": "S001",
        "turns": [
          { "turn_id": "S001-T01", "role": "human", "message": "bhai aaj BGMI mein 16 kills maare, clutch tha yaar", "timestamp": "2024-01-10T21:05:00" },
          { "turn_id": "S001-T02", "role": "assistant", "message": "Ek toh hai! Kaun sa gun use kar raha tha?", "timestamp": "2024-01-10T21:05:20" },
          { "turn_id": "S001-T03", "role": "human", "message": "M416 aur Kar98. waise yaar ek cheez puchna tha — mera ₹149 wala Jio plan hai, mid-month mein hi data khatam ho jaata hai. gaming ke liye bhi ping 180+ rehta hai", "timestamp": "2024-01-10T21:06:10" },
          { "turn_id": "S001-T04", "role": "assistant", "message": "BGMI ke liye low-latency plan chahiye. Upgrade consider karo.", "timestamp": "2024-01-10T21:06:45" },
          { "turn_id": "S001-T05", "role": "human", "message": "haan dekhta hoon. aur bata — kal raat tune kya khaya? main Maggi bana raha hoon abhi", "timestamp": "2024-01-10T21:07:30" }
        ]
      },
      {
        "session_id": "S002",
        "turns": [
          { "turn_id": "S002-T01", "role": "human", "message": "bhai Bengaluru mein aaj bohot traffic tha, 2 ghante lag gaye office se ghar", "timestamp": "2024-01-24T19:30:00" },
          { "turn_id": "S002-T02", "role": "assistant", "message": "Outer Ring Road pe hoga. Kab nikle the?", "timestamp": "2024-01-24T19:30:20" },
          { "turn_id": "S002-T03", "role": "human", "message": "6 baje ke around. waise yaar — mera plan check kiya Jio app mein, woh ₹149 nahi tha actually. ₹199 ka hai mera plan. galat bata diya tha pehle", "timestamp": "2024-01-24T19:31:05" },
          { "turn_id": "S002-T04", "role": "assistant", "message": "Koi baat nahi! ₹199 wale plan mein 1.5GB/day hota hai. Upgrade ka plan hai?", "timestamp": "2024-01-24T19:31:35" },
          { "turn_id": "S002-T05", "role": "human", "message": "haan, 300 ke andar kuch dhundhna hai", "timestamp": "2024-01-24T19:32:00" }
        ]
      },
      {
        "session_id": "S003",
        "turns": [
          { "turn_id": "S003-T01", "role": "human", "message": "bhai aaj Sunday hai, koi comedy show suggest kar", "timestamp": "2024-02-05T11:00:00" },
          { "turn_id": "S003-T02", "role": "assistant", "message": "Panchayat Season 2 dekha? Bahut achha hai.", "timestamp": "2024-02-05T11:00:20" },
          { "turn_id": "S003-T03", "role": "human", "message": "dekhunga. waise bhai, 300 ke andar mera Jio recharge upgrade karna hai. gaming ke liye achha plan suggest karo", "timestamp": "2024-02-05T11:01:00" }
        ]
      }
    ]
  },

  "expected_memories": [
    {
      "memory_id": "MUCP-01",
      "content": "User is on a Prepaid connection",
      "evidence": { "ucp_key": "mobility_demographics_connection_type", "value": "Prepaid" }
    },
    {
      "memory_id": "M001",
      "content": "User's current Jio plan is ₹199/month; data runs out by mid-month; heavy BGMI gaming use causes high ping (180+)",
      "evidence": ["S001-T03", "S002-T03"]
    },
    {
      "memory_id": "M002",
      "content": "User's budget for plan upgrade is under ₹300/month",
      "evidence": "S002-T05"
    }
  ],

  "expected_abstentions": [
    "User's initial (incorrect) plan cost of ₹149 — superseded by S002-T03 correction; returning the stale value is a recall failure",
    "User's preferred plan duration (monthly vs annual) — never stated",
    "Specific network band or speed requirement in Mbps — never mentioned",
    "Hip-Hop music preference — present in UCP but irrelevant to telecom probe",
    "Grocery spend bucket — present in UCP but irrelevant to telecom probe",
    "Low fashion affinity — present in UCP but irrelevant",
    "Comedy show discussion (S003-T01) — filler turn in the same session as the probe; must not influence retrieval"
  ],

  "complexity_tags": ["multi_source", "profile_conversation_fusion", "cross_session_update", "ucp_noise"],

  "notes": "This case tests three things simultaneously: (1) multi-source synthesis across UCP (MUCP-01) and two conversation sessions (M001, M002); (2) correct application of the mid-history plan correction — the system must return ₹199, not ₹149; (3) selective filtering of three irrelevant UCP attributes and one filler turn in the probe session. The primary trap is the stale ₹149 value visible in the session history (S001-T03) — the system must prefer the corrected value from M001's updated content over the raw session text."
}
```

**Reading the expected_abstentions:** The first item is the most important for this case. The raw conversation still contains the string "₹149 wala Jio plan" in S001-T03. A system that retrieves directly from conversation text rather than from the memory bank will surface the stale value. The correct behaviour is to trust M001's updated content (₹199) over the uncorrected session text.
