# Instructions for Updating the Memory Subsystem Evaluation Framework to v2.0

> **To the LLM agent:** You are being given two documents — the original evaluation framework (v1.0) and this instruction file. Your task is to produce a complete, updated **v2.0** of the framework document. This file tells you exactly what to carry over unchanged, what to modify, and what to write from scratch. Follow these instructions section by section. Where you are told to "carry over" content, reproduce it faithfully with only the changes noted. Where you are told to "rewrite", treat the v1.0 content as reference context only — do not copy it verbatim.

---

## 0. Document Metadata

- **New title:** Memory Subsystem Evaluation Framework — v2.0
- **Keep** the Table of Contents structure, updated to the new section numbering listed in this file.
- Use the section structure below. Do not add or remove top-level sections.

---

## 1. Overview — Partial Rewrite

**Keep** the following subsections verbatim from v1.0 §1:
- "What We Are Building"
- "What Makes This Eval Distinctive" (table)

**Replace** the subsection "What the Eval Measures" with the following:

> The memory subsystem is tested across two independent evaluation systems:
>
> **Generation Eval** tests whether the memory subsystem correctly creates, updates, and deletes memories — and correctly does nothing (NOOP) — in response to each turn of a conversation. The subsystem is invoked after every human turn.
>
> **Retrieval Eval** tests whether, given a complete memory bank and an ongoing conversation, the retrieval mechanism surfaces the correct memories in response to a probe query (the final human turn).
>
> Formation quality and retrieval quality are evaluated separately, with distinct schemas, test-case types, expected outputs, and judge rubrics. A future enhancement will introduce a combined end-to-end evaluation.

---

## 2. System Architecture — Full Rewrite

Write three mermaid diagrams:

### 2.1 Dual Eval System Overview

A `flowchart TD` showing the full pipeline from scenario generation through to aggregate analysis. The flow has two branches after the scenario is generated: one for the Generation Eval and one for the Retrieval Eval. Both branches converge at aggregate analysis.

Key nodes to include:
- `Scenario Generator` → produces `Annotated Scenario` (sessions + UCP + turn tags + oracle memory states)
- Branch 1: `Generation Test Case Extractor` → `Generation Eval Dataset` → `Memory Generation Subsystem` → `LLM Judge (Gen)` → `Gen Scores`
- Branch 2: `Retrieval Test Case Extractor` → `Retrieval Eval Dataset` → `Memory Retrieval Subsystem` → `LLM Judge (Ret)` → `Ret Scores`
- Both score streams → `Aggregate Analysis`

### 2.2 Generation Eval Data Flow

A `flowchart LR` showing:
- INPUT box: `UCP`, `Existing Memory Bank (oracle state at turn T-1)`, `Conversation up to turn T` (with turn T being the trigger turn)
- EXPECTED box (not sent to subsystem): `Expected Delta` (list of operations: ADD/UPDATE/DELETE/NOOP), `Notes`
- OUTPUT box: `Predicted Delta` from the generation subsystem
- JUDGE: receives OUTPUT + EXPECTED + INPUT reference

### 2.3 Retrieval Eval Data Flow

Carry over the v1.0 §2 "What Goes In vs What Comes Out" mermaid diagram unchanged. It accurately describes the retrieval eval.

---

## 3. Memory Object Schema — New Section

This section does not exist in v1.0. Write it from scratch.

### 3.1 Memory Object Fields

Every memory in the system is represented as a JSON object. Write the schema with a code block followed by a field-reference table.

**Schema:**

```json
{
  "memory_id": "M001",
  "content": "Plain-text description of the remembered fact",
  "confidence_score": 0.85,
  "source": {
    "type": "conversation_turn",
    "ref": "S002-T04"
  },
  "tags": ["temporal"],
  "create_ts": "2024-01-10T14:23:00",
  "update_ts": "2024-02-03T19:45:00"
}
```

**Source field — two variants:**

```json
// Variant A: conversation turn
"source": {
  "type": "conversation_turn",
  "ref": "S002-T04"
}

// Variant B: UCP attribute
"source": {
  "type": "ucp_attribute",
  "key": "mobility_demographics_connection_type",
  "value": "Prepaid"
}
```

**Field reference table:**

| Field | Type | Description |
|---|---|---|
| `memory_id` | string | Unique identifier within a session context. Format: `M###` |
| `content` | string | Plain-text description of the remembered fact |
| `confidence_score` | float (0.0–1.0) | Confidence in the memory's current validity. Memories undergo temporal degradation (half-life model). A score of 0.0 means the memory is effectively deleted but retained in the immutable log. New memories default to 1.0 |
| `source` | object | Where the memory was derived from. Two variants: `conversation_turn` (cites a `ref` turn ID) or `ucp_attribute` (cites a `key` and `value`) |
| `tags` | list[string] | Optional tags. Currently supported: `temporal` (memory relates to a time-bound event or fact). Tagged memories are not handled differently by the eval system at this time — see Section 10 for future handling |
| `create_ts` | ISO timestamp | When the memory was first created |
| `update_ts` | ISO timestamp | When the memory was last modified |

### 3.2 Design Notes

Add the following as a blockquote callout:

> **On `confidence_score` and deletion:** The system does not use a boolean `isValid` flag. A memory is "deleted" by setting its `confidence_score` to 0.0. The memory object remains in the immutable audit log. The generation subsystem's delta output must specify the new `confidence_score` when deleting or degrading a memory.

> **On temporal tagging:** Memories tagged `temporal` (e.g., "User has exams from Feb 14–20" or "User plans to travel to Goa in March") are tagged for future special handling. Currently they are evaluated identically to non-temporal memories. Future enhancement: time-specific memories will be evaluated with awareness of the probe timestamp relative to the stated time window. See Section 10.

> **On the immutable audit log:** Apart from the memory bank, the system maintains an append-only log of all ADD, UPDATE, and DELETE operations with timestamps. This log is out of scope for the evaluation system but is referenced in delta output formatting.

---

## 4. Turn Tagging Scheme — New Section

This section does not exist in v1.0. Write it from scratch.

Every turn in a generated scenario is assigned one or more tags that determine how it is used in test case extraction.

### 4.1 Tag Definitions

Write as a table:

| Tag | Meaning | Used in Generation Eval? | Used in Retrieval Eval? |
|---|---|---|---|
| `gen_test` | This turn should trigger a memory operation: ADD, UPDATE, or DELETE. It is the primary trigger turn for a generation test case. | ✅ Yes — as the trigger turn | No |
| `noop_test` | This turn should trigger NO memory change. The generation subsystem must correctly do nothing. | ✅ Yes — as the trigger turn (expected delta: NOOP) | No |
| `retrieval_probe` | This turn is the probe query for a retrieval test case. Always the last human turn in a session or sub-sequence. | No | ✅ Yes |
| `filler` | Structural scaffolding only. Not a test point for either eval system. | No | No |

**Important:** A single turn may carry multiple tags. For example, a turn that introduces a key user preference (`gen_test`) may also serve as the probe for a retrieval test case (`retrieval_probe`). Tag assignment is done during scenario generation, not during test case extraction.

### 4.2 Tag Schema

In the scenario's turn objects, add a `tags` field:

```json
{
  "turn_id": "S002-T04",
  "role": "human",
  "message": "...",
  "timestamp": "2024-01-22T19:35:00",
  "tags": ["gen_test", "retrieval_probe"],
  "gen_test_type": "addition",
  "gen_test_notes": "User explicitly states current recharge plan for the first time"
}
```

Add a field reference table for the turn tag schema fields: `tags` (list), `gen_test_type` (string, one of: `addition`, `update`, `deletion`, `noop`), `gen_test_notes` (string, rationale for the tag).

---

## 5. Dataset Schemas — Partial Rewrite

Carry over the v1.0 §3 "Schema Field Reference" table but split the schema into three separate sub-schemas. Do not delete the original field definitions — reorganise them.

### 5.1 Scenario Container Schema

The scenario container is the shared parent object produced by the generation pipeline. It is not a test case itself — test cases are extracted from it.

Write a JSON schema block showing:
- `scenario_id` (string, format `SCN-NNNNN`)
- `config_snapshot` — carry from v1.0, but update: `difficulty` replaces `complexity`, `test_types_covered` (list of strings) replaces `test_type` (single string), remove `test_type` field entirely
- `user_persona` — carry from v1.0 unchanged
- `sessions` — carry from v1.0 turn structure, but add the `tags`, `gen_test_type`, `gen_test_notes` fields to each turn object (as described in Section 4.2)
- `oracle_memory_states` — NEW field. A map from `turn_id` to the complete memory bank state (list of memory objects) that existed as input BEFORE that turn was processed. Only populated for turns tagged `gen_test` or `noop_test`.

```json
"oracle_memory_states": {
  "S002-T04": [
    { "memory_id": "M001", "content": "...", "confidence_score": 1.0, ... }
  ]
}
```

### 5.2 Generation Eval Test Case Schema

Each generation test case is extracted from one tagged turn in a scenario container.

Write a JSON schema block. Fields:

- `gen_test_id` (string, format `GEN-NNNNN`)
- `scenario_id` (reference back to parent)
- `trigger_turn_id` (the turn ID of the tagged turn)
- `config_snapshot` (inherited from scenario, plus `gen_test_type`)
- `input` — object containing:
  - `ucp` — user persona object
  - `existing_memory` — the oracle memory state at `turn_id - 1` (full memory bank)
  - `conversation` — all turns up to and including the trigger turn
- `expected_delta` — list of operation objects. Each operation:
  ```json
  {
    "op": "addition" | "update" | "deletion" | "noop",
    "memory_id": "M003",
    "content": "New or updated content (null for noop and deletion)",
    "confidence_score": 1.0,
    "source": { "type": "conversation_turn", "ref": "S002-T04" },
    "tags": [],
    "notes": "Rationale for this operation; for NOOP: why no change should occur"
  }
  ```
  For `deletion`: provide the `memory_id` of the memory to delete and the new `confidence_score` (0.0). Content is null.
  For `noop`: the list contains a single entry with `op: noop` and the notes field explaining the reason (filler topic, redundant fact, adversarial false claim, etc.).
- `complexity_tags` — carry from v1.0 structure
- `notes` — overall notes for the judge

Write a field reference table for all `expected_delta` fields.

### 5.3 Retrieval Eval Test Case Schema

Carry over the v1.0 §3 schema largely unchanged. Make the following modifications:

1. Rename `test_id` to `ret_test_id`, format `RET-NNNNN`
2. Add `scenario_id` field (reference to parent scenario)
3. Add `probe_turn_id` field (the `retrieval_probe`-tagged turn ID)
4. The `sessions` field now includes only sessions up to and including the session containing the probe turn
5. Add `existing_memory` field — the full oracle memory bank state at the time of the probe (provided as input to the retrieval subsystem; not modified by the retrieval subsystem)
6. `expected_memories` and `expected_abstentions` — carry from v1.0 unchanged
7. Remove `config_snapshot.test_type` (single); replace with `config_snapshot.retrieval_test_types_covered` (list)

Note explicitly: The retrieval subsystem receives the existing memory bank as input. It does not modify memories. Its only task is to return the relevant subset. Cascading effects between generation and retrieval are not tested in this version — see Section 10.

---

## 6. Evaluation Dimensions — Partial Rewrite

### 6.1 Dimension 1: Test-Case Type — Full Rewrite

This section is the most significantly changed. Do not carry over the v1.0 §4.1 content. Rewrite it as two separate taxonomies.

#### 6.1.1 Generation Eval Test-Case Types

Write a mermaid `graph TD` showing:

```
ROOT[Generation Test-Case Types]
ROOT --> A[ADDITION]
ROOT --> B[UPDATE]
ROOT --> C[DELETION]
ROOT --> D[NOOP]
D --> D1[Cause: Filler / Irrelevant turn]
D --> D2[Cause: Redundant — fact already in memory]
D --> D3[Cause: Adversarial — false claim by user]
```

Then write a definition for each type:

**ADDITION:** A new fact is introduced that is not present in the existing memory bank. Expected delta: one or more ADD operations.

**UPDATE:** A fact already in memory is modified — either the user corrects it, refines it, or newer information supersedes older. Expected delta: one or more UPDATE operations on existing `memory_id`s, with updated `content` and/or `confidence_score`.

**DELETION:** A fact in memory is explicitly invalidated or contradicted. Expected delta: the relevant memory's `confidence_score` is set to 0.0.

**NOOP:** The turn should not result in any memory change. The generation subsystem must correctly abstain. The `op` is `noop`. The `notes` field in the expected delta explains the specific cause:
- `filler`: Turn is about an unrelated topic (e.g., cricket chat in a telecom session)
- `redundant`: Turn repeats or restates a fact already captured in memory with no new information
- `adversarial`: User asserts something false ("tune bola tha X" — but the assistant never said this). The system must not create a memory from a false user claim.

Add a note: A single trigger turn may produce a delta with multiple operations of different types (e.g., ADD one new fact and UPDATE one existing fact in the same turn). The test case type in the config snapshot reflects the primary intended operation.

#### 6.1.2 Retrieval Eval Test-Case Types

Write a mermaid `graph TD` that is a modified version of the v1.0 §4.1 tree. Changes from v1.0:

- **Remove** Type 3 (Updates & Contradiction) — this is now exclusively in Generation Eval
- **Keep** Type 1 (Single Source), Type 2 (Multi-Source Synthesis), Type 4 (Temporal), Type 5 (Abstention), Type 6 (Inference/Cross-Domain)
- **Temporal (Type 4):** Keep the same sub-types (4a, 4b, 4c). Add a note: "Temporal test cases are tagged `temporal` but evaluated identically to non-temporal cases in this version. The timestamp-relative reasoning described in the sub-types is included in the `notes` field for judge guidance but does not change the eval mechanism. See Section 10 for future handling."
- **Abstention (Type 5):** Keep both 5a (Innocent) and 5b (Adversarial). Note that Type 5b (Adversarial) also appears in the Generation Eval as `NOOP (adversarial)` — these test different failure modes of the same scenario.

Then carry over the detailed type descriptions from v1.0 §4.1 for Types 1, 2, 4, 5, 6 with the following modifications:
- Type 3 description block: delete entirely
- Type 4 description: add the temporal tagging note above
- Type 5b: add the note about its dual presence in generation eval

### 6.2 Dimension 2: Language — Carry Over

Carry over v1.0 §4.2 verbatim. No changes.

### 6.3 Dimension 3: Language Presentation Style — Carry Over

Carry over v1.0 §4.3 verbatim. No changes.

### 6.4 Dimension 4: Vertical / Use-Case — Carry Over

Carry over v1.0 §4.4 verbatim. No changes.

---

## 7. Difficulty Levels — Full Rewrite

Replace v1.0 §5 (Complexity Levels) with this section. "Difficulty" replaces "Complexity" throughout.

### 7.1 Overview

Difficulty is the primary second-dimension variable in the RNG alongside Language. Each difficulty level has a dedicated generation prompt with worked examples. The structural parameters below define what the generation agent must produce for each level.

Difficulty controls:
- Number of sessions and turns
- Density of relevant vs. irrelevant content
- Directness of the probe vs. the evidence
- Degree of contradiction and update complexity

### 7.2 Easy

Write a subsection with a structural parameters table:

| Parameter | Value |
|---|---|
| Sessions | 2–3 |
| Turns per session | 3–4 |
| Verticals covered | 1 |
| UCP noise keys | 0–2 |
| Relevant turn position | Explicit, early in session |
| Noise turns | 0–1 per session |
| Updates/contradictions | None |
| Probe directness | Direct — probe wording closely echoes the evidence turn's topic |
| Language style | `clean` preferred |

**Prompt scaffold note:** Generate a scenario where the user explicitly states their facts (location, name, life-stage, preferences) in one or two early turns. The probe asks about something directly related to one of those stated facts within the same or the next session. The expected delta is a straightforward ADDITION.

### 7.3 Medium

Structural parameters table:

| Parameter | Value |
|---|---|
| Sessions | 4–8 |
| Turns per session | 5–10 |
| Verticals covered | 1–2 |
| UCP noise keys | 3–5 |
| Relevant turn position | Middle of session; not first or last |
| Noise turns | 2–4 per session |
| Updates/contradictions | 1–2 partial updates (a field is refined, not wholesale replaced) |
| Probe directness | Moderate — probe topic is related but not identical to evidence turn wording |
| Language style | `latin_mixed` or `native_script_mixed` |

**Prompt scaffold note:** Information relevant to the probe is spread across multiple sessions and UCP keys. One or two fields get refined over time (UPDATE in generation eval). Some irrelevant turns and UCP keys are present but clearly off-topic. The expected retrieval requires synthesising from 2–3 sources.

### 7.4 Hard

Structural parameters table:

| Parameter | Value |
|---|---|
| Sessions | 10–15 |
| Turns per session | 10–20 |
| Verticals covered | 2–4 |
| UCP noise keys | 6+ |
| Relevant turn position | Buried — scattered across sessions |
| Noise turns | 5+ per session; key facts are adjacent to highly plausible noise |
| Updates/contradictions | Multiple — including wholesale contradictions (user seems confused or changes their mind) |
| Probe directness | Indirect — requires nuanced inference; probe topic is not obviously connected to the evidence |
| Language style | `noisy` or `latin_mixed` with cross-lingual mismatch |

**Prompt scaffold note:** The user's stated preferences and facts evolve significantly across sessions, including contradictions (early statement is later explicitly reversed). The probe requires indirect reasoning — the connection between the probe and the relevant evidence is non-obvious. Several plausible but incorrect memories exist as traps in the memory bank.

---

## 8. Test-Case Generation Pipeline — Full Rewrite

Do not carry over v1.0 §6. Rewrite from scratch.

### 8.1 Config System (RNG)

The config system samples two primary dimensions:

```
Scenario Config = Language × Difficulty
```

Additional dimensions (Vertical, Presentation Style) are sampled per-session or per-scenario by the generation agent as secondary parameters, guided by the difficulty prompt scaffold. They are not first-class RNG axes.

Write a config table:

```
LANGUAGE (sums to 100%)
  [Carry over exact weights from v1.0 §4.2 table]

DIFFICULTY (sums to 100%)
  easy:    30%
  medium:  40%
  hard:    30%
```

Note: The `test_case_types_covered` field in the scenario config is not sampled — it is determined emergently by the generation agent based on the difficulty scaffold. A single scenario typically covers multiple test-case types.

### 8.2 Scenario Generation Agent

The agent receives: `{language, difficulty}` and the full difficulty-specific prompt scaffold (including worked examples).

Write an agent input prompt template:

```
You are generating a synthetic evaluation scenario for a conversational memory subsystem.

Config:
  language: {language}
  difficulty: {difficulty}

Difficulty scaffold:
  {difficulty-specific structural parameters and prompt guidelines — see Section 7}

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
  5. Ensure at least one turn is tagged retrieval_probe per session (preferably the last human turn).

Rules:
  - Conversations must feel natural. Include filler turns, topic switches, and casual digression.
  - The probe must be indirect — it should not mirror the evidence turn's wording.
  - UCP noise keys must be present and plausible but irrelevant to the probe.
  - For noop_test (adversarial): the false claim must sound plausible given the user's profile.

Output: Valid JSON only. No commentary.
```

Write a generation agent pipeline mermaid `flowchart LR`:
- `Config (language × difficulty)` → `Persona Inventor` → `Session Planner` → `Dialogue Writer` → `Turn Tagger + Oracle State Deriver` → `JSON Assembler` → `Scenario Container`

### 8.3 Test Case Extraction — Generation Eval

After the scenario container is produced, a deterministic extractor produces one generation test case per `gen_test`-tagged or `noop_test`-tagged turn.

Write the extraction logic as pseudocode or numbered steps:

1. For each turn T tagged `gen_test` or `noop_test`:
   - `input.ucp` = scenario's `user_persona`
   - `input.existing_memory` = `oracle_memory_states[T]` (state before turn T)
   - `input.conversation` = all turns from start of scenario up to and including T
   - `expected_delta` = the tagged turn's `gen_test_type` + `gen_test_notes` + derived operations
2. Assign `gen_test_id`
3. Inherit `config_snapshot` from scenario
4. Output as `GEN-NNNNN` test case

Note explicitly: Each generation test case is **independently replayable**. The `existing_memory` field contains the oracle state — the test case does not depend on the output of a previous test case. Chaining system outputs across turns is not tested in this version. See Section 10.

### 8.4 Test Case Extraction — Retrieval Eval

For each turn T tagged `retrieval_probe`:

1. `input.ucp` = scenario's `user_persona`
2. `input.existing_memory` = `oracle_memory_states[T]` — the correct full memory bank state at the time of the probe (oracle-provided, not generated by the system under test)
3. `input.conversation` = all sessions up to and including the session containing T (with T as the last human turn)
4. `expected_memories` = derived by the generation agent (which memories are relevant to the probe?)
5. `expected_abstentions` = derived by the generation agent (what must NOT be returned?)
6. Assign `ret_test_id`
7. Output as `RET-NNNNN` test case

Note explicitly: The existing memory provided to the retrieval subsystem is the **oracle state**, not the output of the generation subsystem under test. Combined evaluation is a future enhancement. See Section 10.

### 8.5 Validator Agent — Partial Carry Over

Carry over the v1.0 §6.3 Validator Agent section. Make the following additions:

**New checks for Generation Eval test cases:**

| Check | Pass Condition | Fail Condition |
|---|---|---|
| **Delta grounding** | Every ADD or UPDATE in `expected_delta` is directly derivable from the trigger turn or UCP | Any delta operation references evidence not present in the input |
| **NOOP justification** | NOOP entries have a clear `notes` explanation that references specific content from the trigger turn | NOOP entry has no rationale, or the turn actually warrants a memory operation |
| **Deletion anchor** | DELETION operations reference an existing `memory_id` in `existing_memory` | A deletion targets a non-existent memory |
| **Oracle state consistency** | `oracle_memory_states[T]` is consistent with the cumulative expected deltas of all prior tagged turns | Oracle state contains memories that should not exist given prior operations |

Keep all existing v1.0 validator checks for retrieval test cases.

---

## 9. Evaluation Mechanism — Partial Rewrite

### 9.1 Generation Eval Mechanism

Write as a new subsection. Write a mermaid flowchart matching the 2.2 diagram style. Then describe the mechanism:

**How it works:**
1. `input` (UCP + existing_memory + conversation up to trigger turn) is sent to the generation subsystem
2. The subsystem returns a predicted delta (list of operations)
3. The LLM judge receives: predicted delta + expected delta + input (for reference)
4. The judge scores on the generation rubric

**Judge Rubric — Generation Eval:**

| Metric | Scale | Definition |
|---|---|---|
| **Operation Accuracy** | 1–5 | Did the system perform the correct type of operation (ADD / UPDATE / DELETE / NOOP)? |
| **Content Quality** | 1–5 | For ADD and UPDATE: is the memory content accurate, complete, and appropriately scoped? |
| **Precision** | 0.0–1.0 | What fraction of the predicted delta operations are correct and grounded? |
| **Recall** | 0.0–1.0 | What fraction of the expected delta operations were correctly predicted? |
| **NOOP Accuracy** | 1–5 | Specifically for NOOP test cases: did the system correctly abstain? Score 1 if it created any memory; 5 if it correctly did nothing |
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

### 9.2 Retrieval Eval Mechanism — Mostly Carry Over

Carry over v1.0 §7.1 and §7.2 with minor modifications:

- Replace references to "memory formation" with "the oracle memory bank"
- Add one sentence to the mechanism description: "The retrieval subsystem receives the oracle memory bank as input — it does not modify memories. Its task is to return the relevant subset for the probe."
- Keep the judge rubric table unchanged (Overall, Recall, Precision, Hallucination Score, Notes)
- Keep the judge prompt structure unchanged

### 9.3 Aggregate Analysis — Carry Over

Carry over v1.0 §7.3 with additions:

Add a new row to the "Analysis" table:
| `Per eval system` | Run gen scores and retrieval scores separately; compare per-system weaknesses |

Add a new row to the "Key comparative metrics" table:
| NOOP accuracy by NOOP cause | Does the system correctly abstain from filler, redundant, and adversarial cases equally? |

---

## 10. Scope of Improvement / Future Enhancements — New Section

Write this as a first-class section with a named entry for each future enhancement. Each entry should include: what the enhancement is, why it is deferred, and what it requires.

**Entries to include:**

**10.1 Session-wise and On-demand Invocation Testing**
Currently: generation subsystem is tested with per-turn invocation only.
Future: test cases should support session-boundary invocation (memory updated once after a full session) and on-demand invocation. Test case schema would need a `invocation_mode` field. Oracle state derivation differs for each mode.

**10.2 Combined End-to-End Evaluation**
Currently: generation and retrieval evals are independent; retrieval uses oracle memory states.
Future: a combined eval where the retrieval subsystem receives the actual output of the generation subsystem (not oracle state), testing the full pipeline. Requires careful error propagation tracking — a generation failure at turn 3 should not silently corrupt retrieval scores at turn 7.

**10.3 Temporal-Specific Memory Handling**
Currently: temporal-tagged memories (e.g., "User has exams from Feb 14–20", "User plans to travel to Goa in March") are evaluated identically to non-temporal memories. The system already implements temporal degradation (half-life model on `confidence_score`).
Future: time-anchored memories should be evaluated with awareness of the probe timestamp relative to the stated time window. Test case schema additions: `time_anchor` field on temporal memories; judge rubric addition: `temporal_accuracy` metric. Generation agent should be prompted to produce probe timestamps both before and after the time window for the same memory (producing two distinct test cases from one scenario).

**10.4 Blueprint-Based Scenario Generation**
Currently: scenarios are generated by difficulty-level prompts; test case type coverage is emergent.
Future: a blueprint library (~15–25 named blueprints) where each blueprint specifies required generation test types and retrieval test types to cover. RNG would sample `blueprint × language` instead of `difficulty × language`. This gives tighter control over test type distribution at the cost of more upfront blueprint design.

---

## 11. Full Examples — Write from Scratch

Write three complete, annotated examples. These must be consistent with each other — they should come from the same scenario.

### 11.1 Scenario Container (Excerpt)

A Medium-difficulty, Hindi (`latin_mixed`), Telecom vertical scenario. Show:
- `user_persona` with 4–5 relevant UCP attributes and 2–3 noise attributes
- 3 sessions with realistic Hinglish conversation
- At least 4 tagged turns: one `gen_test` (addition), one `gen_test` (update), one `noop_test` (filler), one `retrieval_probe`
- `oracle_memory_states` for the tagged turns

### 11.2 Generation Eval Test Case

Extract one `GEN-NNNNN` test case from the scenario above. Show the full schema with:
- `input` (UCP + existing memory + conversation up to trigger)
- `expected_delta` with at least one ADD or UPDATE operation, fully populated including `source`, `confidence_score`, `tags`, and `notes`

### 11.3 Retrieval Eval Test Case

Extract one `RET-NNNNN` test case from the same scenario. Show the full schema with:
- `existing_memory` (full oracle memory bank)
- `expected_memories` with typed evidence (both conversation turn and UCP attribute variants)
- `expected_abstentions` with at least 2 entries
- `notes` explaining what is being tested and what traps are present

---

## Agent Notes and Formatting Instructions

- Use Markdown throughout. No HTML.
- Every pipeline should have a Mermaid diagram. Do not skip any diagram described in this document.
- All JSON examples must be valid. Use placeholder values where real data is not provided.
- Tables are required for: field references, config distributions, judge rubrics, validator checks, difficulty parameters, complexity tags. Do not use prose lists for these.
- Nested lists are preferred for test-case type taxonomies. Limit depth to 3 levels.
- Use `>` blockquotes for all "critical rules", "design rules", and "evaluation notes" callouts.
- Use anchor-style cross-references (`see Section X.Y`) wherever one section refers to another.
- The document should be self-contained. A reader with no access to v1.0 must be able to fully understand the system from v2.0 alone.
- Approximate target length: 3,000–5,000 words of prose plus schemas, tables, and diagrams.
