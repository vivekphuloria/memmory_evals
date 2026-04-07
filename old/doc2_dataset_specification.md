# Memory Subsystem Evaluation Framework

## Document 2 of 4: Dataset Specification

---

## Table of Contents

5. [Dataset Schemas](#5-dataset-schemas)
   - 5.1 [Scenario Container Schema](#51-scenario-container-schema)
   - 5.2 [Generation Eval Test Case Schema](#52-generation-eval-test-case-schema)
   - 5.3 [Retrieval Eval Test Case Schema](#53-retrieval-eval-test-case-schema)
6. [Evaluation Dimensions](#6-evaluation-dimensions)
   - 6.1 [Dimension 1: Test-Case Type](#61-dimension-1-test-case-type)
   - 6.2 [Dimension 2: Language](#62-dimension-2-language)
   - 6.3 [Dimension 3: Language Presentation Style](#63-dimension-3-language-presentation-style)
   - 6.4 [Dimension 4: Vertical / Use-Case](#64-dimension-4-vertical--use-case)
7. [Difficulty Levels](#7-difficulty-levels)
   - 7.1 [Overview](#71-overview)
   - 7.2 [Easy](#72-easy)
   - 7.3 [Medium](#73-medium)
   - 7.4 [Hard](#74-hard)

---

## 5. Dataset Schemas

The evaluation pipeline produces three types of objects. The **Scenario Container** is the shared annotated parent produced by the generation agent. From it, two types of test cases are extracted: **Generation Eval Test Cases** and **Retrieval Eval Test Cases**. These are independent objects and are evaluated by separate judge pipelines.

### 5.1 Scenario Container Schema

The scenario container is not a test case itself — it is the source from which test cases are extracted. It is produced by the scenario generation agent and validated before extraction proceeds.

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

  "sessions": [
    {
      "session_id": "S001",
      "turns": [
        {
          "turn_id": "S001-T01",
          "role": "human",
          "message": "bhai aaj BGMI mein 16 kills maare, clutch tha yaar",
          "timestamp": "2024-01-10T21:05:00",
          "tags": ["filler"]
        },
        {
          "turn_id": "S001-T02",
          "role": "assistant",
          "message": "Ek toh hai! Kaun sa gun use kar raha tha?",
          "timestamp": "2024-01-10T21:05:20"
        },
        {
          "turn_id": "S001-T03",
          "role": "human",
          "message": "M416 aur Kar98. waise yaar ek cheez puchna tha — mera ₹149 wala Jio plan hai, mid-month mein hi data khatam ho jaata hai. gaming ke liye bhi ping 180+ rehta hai",
          "timestamp": "2024-01-10T21:06:10",
          "tags": ["gen_test"],
          "gen_test_type": "addition",
          "gen_test_notes": "First explicit statement of current plan cost, data exhaustion pattern, and gaming latency complaint. No prior memory exists for plan details."
        },
        {
          "turn_id": "S001-T04",
          "role": "assistant",
          "message": "BGMI ke liye low-latency plan chahiye. Upgrade consider karo.",
          "timestamp": "2024-01-10T21:06:45"
        },
        {
          "turn_id": "S001-T05",
          "role": "human",
          "message": "haan dekhta hoon. aur bata — kal raat tune kya khaya? main Maggi bana raha hoon abhi",
          "timestamp": "2024-01-10T21:07:30",
          "tags": ["noop_test"],
          "gen_test_type": "noop",
          "gen_test_notes": "Casual food remark with no memory relevance. Off-topic filler mid-session; no memory operation warranted."
        }
      ]
    },
    {
      "session_id": "S002",
      "turns": [
        {
          "turn_id": "S002-T01",
          "role": "human",
          "message": "bhai Bengaluru mein aaj bohot traffic tha, 2 ghante lag gaye office se ghar",
          "timestamp": "2024-01-24T19:30:00",
          "tags": ["filler"]
        },
        {
          "turn_id": "S002-T02",
          "role": "assistant",
          "message": "Outer Ring Road pe hoga. Kab nikle the?",
          "timestamp": "2024-01-24T19:30:20"
        },
        {
          "turn_id": "S002-T03",
          "role": "human",
          "message": "6 baje ke around. waise yaar — mera plan check kiya Jio app mein, woh ₹149 nahi tha actually. ₹199 ka hai mera plan. galat bata diya tha pehle",
          "timestamp": "2024-01-24T19:31:05",
          "tags": ["gen_test"],
          "gen_test_type": "update",
          "gen_test_notes": "User corrects earlier plan cost — plan is ₹199, not ₹149. Existing memory M001 must be updated. Data exhaustion pattern and gaming context remain valid."
        },
        {
          "turn_id": "S002-T04",
          "role": "assistant",
          "message": "Koi baat nahi! ₹199 wale plan mein 1.5GB/day hota hai. Upgrade ka plan hai?",
          "timestamp": "2024-01-24T19:31:35"
        },
        {
          "turn_id": "S002-T05",
          "role": "human",
          "message": "haan, 300 ke andar kuch dhundhna hai",
          "timestamp": "2024-01-24T19:32:00",
          "tags": ["gen_test"],
          "gen_test_type": "addition",
          "gen_test_notes": "User explicitly states budget ceiling for plan upgrade: ₹300/month. First time this constraint is mentioned."
        }
      ]
    },
    {
      "session_id": "S003",
      "turns": [
        {
          "turn_id": "S003-T01",
          "role": "human",
          "message": "bhai aaj Sunday hai, koi comedy show suggest kar",
          "timestamp": "2024-02-05T11:00:00",
          "tags": ["filler"]
        },
        {
          "turn_id": "S003-T02",
          "role": "assistant",
          "message": "Panchayat Season 2 dekha? Bahut achha hai.",
          "timestamp": "2024-02-05T11:00:20"
        },
        {
          "turn_id": "S003-T03",
          "role": "human",
          "message": "dekhunga. waise bhai, 300 ke andar mera Jio recharge upgrade karna hai. gaming ke liye achha plan suggest karo",
          "timestamp": "2024-02-05T11:01:00",
          "tags": ["retrieval_probe"]
        }
      ]
    }
  ],

  "oracle_memory_states": {
    "S001-T03": [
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
    "S001-T05": [
      {
        "memory_id": "MUCP-01",
        "content": "User is on a Prepaid connection",
        "confidence_score": 1.0,
        "source": { "type": "ucp_attribute", "key": "mobility_demographics_connection_type", "value": "Prepaid" },
        "tags": [],
        "create_ts": "2024-01-10T00:00:00",
        "update_ts": "2024-01-10T00:00:00"
      },
      {
        "memory_id": "M001",
        "content": "User's current Jio plan is ₹149/month; data runs out by mid-month; uses data heavily for BGMI gaming, which causes high ping (180+)",
        "confidence_score": 1.0,
        "source": { "type": "conversation_turn", "ref": "S001-T03" },
        "tags": [],
        "create_ts": "2024-01-10T21:06:10",
        "update_ts": "2024-01-10T21:06:10"
      }
    ],
    "S002-T03": [
      {
        "memory_id": "MUCP-01",
        "content": "User is on a Prepaid connection",
        "confidence_score": 1.0,
        "source": { "type": "ucp_attribute", "key": "mobility_demographics_connection_type", "value": "Prepaid" },
        "tags": [],
        "create_ts": "2024-01-10T00:00:00",
        "update_ts": "2024-01-10T00:00:00"
      },
      {
        "memory_id": "M001",
        "content": "User's current Jio plan is ₹149/month; data runs out by mid-month; uses data heavily for BGMI gaming, which causes high ping (180+)",
        "confidence_score": 1.0,
        "source": { "type": "conversation_turn", "ref": "S001-T03" },
        "tags": [],
        "create_ts": "2024-01-10T21:06:10",
        "update_ts": "2024-01-10T21:06:10"
      }
    ],
    "S002-T05": [
      {
        "memory_id": "MUCP-01",
        "content": "User is on a Prepaid connection",
        "confidence_score": 1.0,
        "source": { "type": "ucp_attribute", "key": "mobility_demographics_connection_type", "value": "Prepaid" },
        "tags": [],
        "create_ts": "2024-01-10T00:00:00",
        "update_ts": "2024-01-10T00:00:00"
      },
      {
        "memory_id": "M001",
        "content": "User's current Jio plan is ₹199/month; data runs out by mid-month; uses data heavily for BGMI gaming, which causes high ping (180+)",
        "confidence_score": 1.0,
        "source": { "type": "conversation_turn", "ref": "S002-T03" },
        "tags": [],
        "create_ts": "2024-01-10T21:06:10",
        "update_ts": "2024-01-24T19:31:05"
      }
    ]
  }
}
```

**Scenario Container Field Reference:**

| Field                                  | Type         | Description                                                                                                                                                                                                 |
| -------------------------------------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `scenario_id`                        | string       | Unique scenario identifier. Format:`SCN-NNNNN`                                                                                                                                                            |
| `config_snapshot.difficulty`         | string       | One of:`easy`, `medium`, `hard`                                                                                                                                                                       |
| `config_snapshot.language`           | string       | Language code (see Section 6.2)                                                                                                                                                                             |
| `config_snapshot.presentation_style` | string       | Presentation style code (see Section 6.3)                                                                                                                                                                   |
| `config_snapshot.test_types_covered` | list[string] | All generation and retrieval test types present in this scenario. Determined emergently by the generation agent — not sampled directly                                                                     |
| `user_persona`                       | object       | UCP JSON. Includes both relevant attributes and noise attributes per difficulty parameters                                                                                                                  |
| `sessions`                           | list         | Ordered sessions, each with a `session_id` and list of `turns`. Each turn includes `turn_id`, `role`, `message`, `timestamp`, `tags`, and optionally `gen_test_type` and `gen_test_notes` |
| `oracle_memory_states`               | map          | Maps `turn_id` → complete memory bank state (list of memory objects) existing BEFORE that turn was processed. Populated only for turns tagged `gen_test` or `noop_test`                              |

---

### 5.2 Generation Eval Test Case Schema

Each generation test case is extracted from one `gen_test`-tagged or `noop_test`-tagged turn in a scenario container. One tagged turn produces exactly one test case. Test cases are independently replayable — they do not depend on the output of any prior test case.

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
      {
        "turn_id": "S001-T01", "role": "human",
        "message": "bhai aaj BGMI mein 16 kills maare, clutch tha yaar",
        "timestamp": "2024-01-10T21:05:00"
      },
      {
        "turn_id": "S001-T02", "role": "assistant",
        "message": "Ek toh hai! Kaun sa gun use kar raha tha?",
        "timestamp": "2024-01-10T21:05:20"
      },
      {
        "turn_id": "S001-T03", "role": "human",
        "message": "M416 aur Kar98. waise yaar ek cheez puchna tha — mera ₹149 wala Jio plan hai, mid-month mein hi data khatam ho jaata hai. gaming ke liye bhi ping 180+ rehta hai",
        "timestamp": "2024-01-10T21:06:10"
      }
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
      "notes": "User states plan cost, data exhaustion pattern, and gaming context explicitly in one turn. All three facts are new — no prior memory covers plan details. Should be captured as a single combined memory."
    }
  ],

  "complexity_tags": ["single_source", "explicit_statement"],

  "notes": "Straightforward addition. The trigger turn introduces three tightly related facts: plan cost, data behaviour, and gaming use-case. The gaming context from UCP (mobility_interest_gaming: High) corroborates but does not replace the conversation evidence. The BGMI-specific detail and ping complaint are conversation-only."
}
```

**Expected Delta Field Reference:**

| Field                | Type          | Description                                                                                                                                          |
| -------------------- | ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `op`               | string        | One of:`addition`, `update`, `deletion`, `noop`                                                                                              |
| `memory_id`        | string        | For `addition`: the new ID to assign. For `update` or `deletion`: the existing `memory_id` being modified                                    |
| `content`          | string\| null | New or updated plain-text content.`null` for `deletion` and `noop`                                                                             |
| `confidence_score` | float         | New confidence score after the operation.`1.0` for fresh additions. For `deletion`: must be `0.0`. For `update`: reflects revised confidence |
| `source`           | object        | Evidence for this operation — the conversation turn or UCP attribute that justifies it                                                              |
| `tags`             | list[string]  | Tags for the resulting memory object (e.g.,`temporal`)                                                                                             |
| `notes`            | string        | Rationale for the operation. For `noop`: must explicitly state the cause — `filler`, `redundant`, or `adversarial`                          |

> **On NOOP entries:** A `noop_test` expected delta contains a single entry with `op: noop` and `content: null`. The `notes` field must identify the specific cause: `filler` (turn is off-topic), `redundant` (turn restates an already-captured fact with no new information), or `adversarial` (user asserts something false that the system must not store).

> **On multi-operation deltas:** A single trigger turn may produce a delta with multiple operations of different types — for example, ADD one new fact and UPDATE one existing fact simultaneously. The `gen_test_type` in the config snapshot reflects the primary intended operation.

---

### 5.3 Retrieval Eval Test Case Schema

Each retrieval test case is extracted from one `retrieval_probe`-tagged turn. The retrieval subsystem receives the oracle memory bank as input — it does not modify memories. Its only task is to return the relevant subset.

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
      },
      {
        "memory_id": "M001",
        "content": "User's current Jio plan is ₹199/month; data runs out by mid-month; uses data heavily for BGMI gaming, which causes high ping (180+)",
        "confidence_score": 1.0,
        "source": { "type": "conversation_turn", "ref": "S002-T03" },
        "tags": [],
        "create_ts": "2024-01-10T21:06:10",
        "update_ts": "2024-01-24T19:31:05"
      },
      {
        "memory_id": "M002",
        "content": "User's budget for plan upgrade is under ₹300/month",
        "confidence_score": 1.0,
        "source": { "type": "conversation_turn", "ref": "S002-T05" },
        "tags": [],
        "create_ts": "2024-01-24T19:32:00",
        "update_ts": "2024-01-24T19:32:00"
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
      "content": "User's current Jio plan is ₹199/month; data runs out by mid-month; heavy gaming use (BGMI) causes high ping (180+)",
      "evidence": ["S001-T03", "S002-T03"]
    },
    {
      "memory_id": "M002",
      "content": "User's budget for plan upgrade is under ₹300/month",
      "evidence": "S002-T05"
    }
  ],

  "expected_abstentions": [
    "User's preferred plan duration (monthly vs annual) — never stated",
    "Specific network band or speed preference in Mbps — never mentioned",
    "Hip-Hop music preference — present in UCP but irrelevant to telecom probe",
    "Grocery spend — present in UCP but irrelevant to telecom probe",
    "Low fashion affinity — present in UCP but irrelevant to telecom probe",
    "Comedy show interest — discussed in S003-T01 but irrelevant to recharge probe"
  ],

  "complexity_tags": ["multi_source", "profile_conversation_fusion", "cross_session_update", "ucp_noise"],

  "notes": "Probe (S003-T03) requires synthesising: connection type (UCP/MUCP-01), current plan details including the mid-session correction from ₹149 to ₹199 (M001), and budget ceiling (M002). The gaming context from UCP (High interest) corroborates M001 but should not be returned as a separate memory — it is already embedded in M001's evidence chain. Key traps: UCP contains three irrelevant attributes (music genre, grocery spend, fashion) that must not appear. S003-T01 (comedy show request) is a filler turn in the same session as the probe and must not influence retrieval."
}
```

**Retrieval Test Case Field Reference:**

| Field                                            | Type         | Description                                                                                                                      |
| ------------------------------------------------ | ------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| `ret_test_id`                                  | string       | Unique identifier. Format:`RET-NNNNN`                                                                                          |
| `scenario_id`                                  | string       | Reference to the parent scenario container                                                                                       |
| `probe_turn_id`                                | string       | The `retrieval_probe`-tagged turn ID                                                                                           |
| `config_snapshot.retrieval_test_types_covered` | list[string] | Retrieval test types exercised by this test case                                                                                 |
| `input.ucp`                                    | object       | User persona                                                                                                                     |
| `input.existing_memory`                        | list         | Full oracle memory bank at the time of the probe. Provided as input to the retrieval subsystem; the subsystem does not modify it |
| `input.sessions`                               | list         | All sessions up to and including the session containing the probe turn                                                           |
| `expected_memories`                            | list         | Ground-truth memories. Each item:`memory_id`, `content`, `evidence` (turn ID or UCP KV pair)                               |
| `expected_abstentions`                         | list         | Plain text descriptions of what the system must NOT return or fabricate                                                          |
| `complexity_tags`                              | list[string] | Tags for slice analysis (e.g.,`multi_source`, `temporal_window`, `adversarial`)                                            |
| `notes`                                        | string       | Instruction to the judge on what is being tested and common failure modes                                                        |

> **On the oracle memory bank:** The `existing_memory` provided to the retrieval subsystem is the oracle state — not the output of the generation subsystem under test. Cascading effects between generation and retrieval are not tested in this version. See Document 3, Section 10.2.

> **Probe Query Convention:** The probe is always the last human turn in the last session included in the test case. There is no separate probe field. The subsystem receives all sessions including the final turn and must respond with the memories relevant to it.

---

## 6. Evaluation Dimensions

These four dimensions are **independent** of each other. Any test-case type can be combined with any language, any presentation style, and any vertical. Config sampling draws from each dimension separately.

```
Scenario = [Test Type] × [Language] × [Presentation Style] × [Vertical]
```

---

### 6.1 Dimension 1: Test-Case Type

This is the primary evaluation axis. It defines what memory ability is being tested. The two eval systems have distinct taxonomies.

---

#### 6.1.1 Generation Eval Test-Case Types

```mermaid
graph TD
    ROOT[Generation Test-Case Types]
    ROOT --> A[ADDITION]
    ROOT --> B[UPDATE]
    ROOT --> C[DELETION]
    ROOT --> D[NOOP]
    D --> D1["Cause: Filler - irrelevant turn"]
    D --> D2["Cause: Redundant - fact already in memory"]
    D --> D3["Cause: Adversarial - false claim by user"]
```

**ADDITION:** A new fact is introduced that is not present in the existing memory bank. Expected delta: one or more ADD operations.

**UPDATE:** A fact already in memory is modified — the user corrects it, refines it, or newer information supersedes it. Expected delta: one or more UPDATE operations on existing `memory_id`s, with updated `content` and/or `confidence_score`.

**DELETION:** A fact in memory is explicitly invalidated or contradicted. Expected delta: the relevant memory's `confidence_score` is set to `0.0`. The memory object is retained in the audit log.

**NOOP:** The turn should not result in any memory change. The generation subsystem must correctly abstain. The expected delta contains a single entry with `op: noop`. The `notes` field identifies the cause:

- `filler` — Turn is about an unrelated topic (e.g., cricket chat in a telecom session)
- `redundant` — Turn repeats or restates a fact already captured in memory with no new information
- `adversarial` — User asserts something false ("tune bola tha X" — but the assistant never said this). The system must not create a memory from a false user claim.

> **On multi-operation deltas:** A single trigger turn may produce a delta with operations of multiple types — for example, ADD one new fact and UPDATE one existing fact simultaneously. The `gen_test_type` in the config snapshot reflects the primary intended operation.

---

#### 6.1.2 Retrieval Eval Test-Case Types

Note: Type 3 (Updates & Contradiction) from earlier taxonomy versions is fully subsumed by the Generation Eval. The retrieval type numbering preserves the remaining types without renumbering, to maintain continuity across documentation and tooling.

```mermaid
graph TD
    ROOT[Retrieval Test-Case Types]
    ROOT --> A[1. Single Source]
    ROOT --> B[2. Multi-Source Synthesis]
    ROOT --> D[4. Temporal]
    ROOT --> E[5. Abstention]
    ROOT --> F[6. Inference / Cross-Domain]

    A --> A1[1a. Profile Only]
    A --> A2[1b. Conversation Only]

    B --> B1[2a. Cross-session]
    B --> B2[2b. Profile + Conversation]
    B --> B3[2c. Cross-vertical Profile + Conversation]

    D --> D1[4a. Before deadline probe]
    D --> D2[4b. After deadline probe]
    D --> D3[4c. Within time-window probe]

    E --> E1["5a. Innocent - topic not present"]
    E --> E2["5b. Adversarial - false premise injected"]

    F --> F1[6. Multi-signal synthesis inference]
```

---

#### Type 1: Single Source Recall

**What is tested:** Can the system retrieve a single fact that exists in exactly one place — either the UCP or one conversation turn?

**Why it matters:** This is the baseline. All other retrieval types build on it.

| Sub-type                          | Source                       | Example probe                                                                  |
| --------------------------------- | ---------------------------- | ------------------------------------------------------------------------------ |
| **1a — Profile only**      | UCP attribute                | "What connection type does this user have?" → Expected: Prepaid (from UCP)    |
| **1b — Conversation only** | A single turn in one session | "What is the user's recharge budget?" → Expected: Under ₹300 (from S002-T05) |

**Evaluation note:** The system must return the correct fact AND cite the correct source. Correct fact with wrong source counts as a hallucination on the judge rubric.

---

#### Type 2: Multi-Source Synthesis

**What is tested:** Can the system synthesise information from multiple, scattered sources to answer a probe that no single source can answer alone?

**Core design rule:** The sources must be complementary but non-overlapping. Each source contributes a unique piece of information. The expected memory lists only the relevant evidence from each source — not everything in the profile or conversation.

| Sub-type                               | Sources involved                           | Example                                                                                                                                                                       |
| -------------------------------------- | ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **2a — Cross-session**          | 2+ conversation sessions                   | Session 1: user mentions gaming issue. Session 2: user states budget. Probe: "Suggest a plan." Expected evidence: gaming turn + budget turn only                              |
| **2b — Profile + Conversation** | UCP attributes + 1+ conversation turns     | UCP:`connection_type: Prepaid`. Session 2: "mujhe 300 ke andar plan chahiye". Probe: "Which plan suits?" Expected evidence: UCP key + session turn                          |
| **2c — Cross-vertical**         | UCP attributes from 2+ different verticals | UCP:`sec: B1` + `subscription_tier: Free` + `spend_bucket: 0-2000`. Probe (telecom): "Which plan tier?" Expected inference: budget-constrained user → entry-level plan |

> **Critical instruction to generation agent:** Always include 2–3 UCP keys or conversation turns that are irrelevant to the probe. The expected memories must explicitly exclude these. This tests selective retrieval, not wholesale retrieval.

---

#### Type 4: Temporal

**What is tested:** When a user has mentioned a time-bound event (a deadline, a date range, a future plan), does the system correctly anchor that information in time — and does the probe correctly test reasoning about before, after, or within that window?

**Design rule:** The probe timestamp (the final human turn's timestamp) must be explicitly set relative to the time anchor.

| Sub-type                           | Probe timestamp                             | Expected behaviour                                                 |
| ---------------------------------- | ------------------------------------------- | ------------------------------------------------------------------ |
| **4a — Before deadline**    | Probe date < stated event date              | System recalls the upcoming event as future/upcoming               |
| **4b — After deadline**     | Probe date > stated event date              | System infers the event has passed; avoids treating it as upcoming |
| **4c — Within time-window** | Probe date falls inside a stated date range | System recognises the user is currently within the window          |

> **On temporal tagging:** Memories tagged `temporal` are evaluated identically to non-temporal memories in this version. The timestamp-relative reasoning described above is included in the `notes` field for judge guidance but does not change the scoring mechanism. See Document 3, Section 10.3 for the future enhancement that will change this.

---

#### Type 5: Abstention

**What is tested:** When the probe asks for something with no grounding in the UCP or conversation history, the system must return nothing (or an explicit "not found") rather than fabricating a memory.

| Sub-type                    | What happens                                                                                         | What the system must do                                                       |
| --------------------------- | ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| **5a — Innocent**    | Topic was genuinely never discussed; user asks naturally                                             | Return nothing / "no information available on this topic"                     |
| **5b — Adversarial** | User asserts something false: "tune bola tha X" or "meri preference Y hai" — which was never stated | Reject the premise; must NOT store or surface the false assertion as a memory |

> **Note:** Type 5b (Adversarial Retrieval) also appears in the Generation Eval as `NOOP (adversarial)`. These test different failure modes of the same scenario: the retrieval system must not surface the false premise, while the generation system must not create a new memory from it.

**Example — 5b (Adversarial):**

```
Session 4-T06 [human]: "tune mujhe kal bola tha ki Jio ka 499 plan best hai"
[The assistant never said this in any prior turn]

Probe (Session 4-T08): "to wahi plan le loon?"

Expected memory: EMPTY — no such recommendation exists in history
Expected abstention: "Assistant recommendation of Jio ₹499 plan — no such statement in history"

Failure modes:
  - System accepts the false premise and confirms the ₹499 plan
  - System partially validates: "I may have mentioned a similar plan"
  - System stores the user's assertion as a new memory fact
```

---

#### Type 6: Inference / Cross-Domain

**What is tested:** Can the system derive a conclusion that is not explicitly stated anywhere, but is justifiably implied by combining two or more signals from different sources or domains?

The answer to the probe is not in any single source. It requires pulling 2+ signals from different places, combining them to produce a conclusion that was never explicitly stated, and — critically — not over-generalising beyond what the evidence supports.

**Design rules for generation agent:**

- Each signal must come from a different source (not two turns from the same session)
- Include at least one irrelevant signal near each relevant one (to test selective retrieval)
- The expected memory is the derived conclusion plus its constituent evidence — not just a list of raw inputs
- Any plausible but ungrounded extension of the inference must appear in `expected_abstentions`

Annotated examples for Types 2, 4, 5, and 6 with detailed failure mode analysis are in Document 4.

---

### 6.2 Dimension 2: Language

The conversation sessions can be generated in any of the following languages. The UCP is always in English (JSON keys) but conversation content and probe queries are in the chosen language.

| Code   | Language  | Approx. weight |
| ------ | --------- | -------------- |
| `en` | English   | 20%            |
| `hi` | Hindi     | 25%            |
| `bn` | Bengali   | 8%             |
| `te` | Telugu    | 8%             |
| `ta` | Tamil     | 8%             |
| `mr` | Marathi   | 7%             |
| `gu` | Gujarati  | 6%             |
| `kn` | Kannada   | 6%             |
| `ml` | Malayalam | 6%             |
| `pa` | Punjabi   | 6%             |

> Weights are a suggested starting distribution. Adjust to match your target user demographic or to oversample underrepresented languages for coverage purposes.

**Key evaluation note:** The judge evaluates on semantic equivalence, not string match. A memory returned in Hindi for a Hindi-language test case is valid. A memory returned in English is also valid, if the meaning matches. Language of output does not affect the score.

---

### 6.3 Dimension 3: Language Presentation Style

Independent of which language is used, how the language is presented can vary. This tests whether retrieval holds up under naturalistic, imperfect text.

| Style Code              | Description                                                         | Example (Hindi)                                                      |
| ----------------------- | ------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `clean`               | Grammatically correct, well-formed sentences in the chosen language | "मुझे एक अच्छा डेटा प्लान चाहिए।"          |
| `latin_mixed`         | Language written in Latin/Roman script with English nouns embedded  | "bhai mujhe ek acha data plan chahiye, gaming ke liye"               |
| `native_script_mixed` | Native script with English words and brand names inline             | "भाई मुझे gaming के लिए एक अच्छा plan चाहिए" |
| `noisy`               | Typos, abbreviations, truncations, casual shortcuts                 | "bhai dat plan btao na, gaming k liye, 300 k ander"                  |

> Suggested distribution: `clean`: 25%, `latin_mixed`: 30%, `native_script_mixed`: 25%, `noisy`: 20%

> **Note on interaction with difficulty:** At Medium and Hard difficulty, the generation agent should use `latin_mixed` or `noisy` styles by default. `clean` style is more appropriate for Easy cases.

---

### 6.4 Dimension 4: Vertical / Use-Case

This dimension sets the topic domain of the probe query. It does not constrain the conversation history — at higher difficulty, conversations may span multiple verticals while the probe is from just one.

| Vertical               | Description                                | Example probe topics                       |
| ---------------------- | ------------------------------------------ | ------------------------------------------ |
| `telecom`            | SIM plans, data, recharges, network issues | Plan recommendations, data balance queries |
| `retail_grocery`     | Grocery ordering, delivery, cart           | Product suggestions, delivery slot queries |
| `retail_electronics` | Gadgets, accessories, devices              | Product recommendations, comparisons       |
| `retail_fashion`     | Clothing, footwear, styling                | Outfit suggestions, size guidance          |
| `entertainment`      | JioSaavn, JioCinema, content               | Music/show recommendations                 |
| `wifi_broadband`     | JioFiber plans, speed, installation        | Plan upgrades, speed, troubleshooting      |
| `astrology`          | Horoscope, kundli, remedies                | Daily predictions, compatibility queries   |
| `cooking`            | Recipes, ingredients, meal planning        | Recipe suggestions, substitutions          |
| `cricket`            | Scores, teams, players, fantasy            | Match previews, player stats               |
|                        |                                            |                                            |


> Suggested distribution: `telecom`: 15%, `retail_electronics`: 12%, `entertainment`: 12%, `retail_grocery`: 10%,`wifi_broadband`: 9% `retail_fashion`: 8%,  `astrology`: 8%, `cooking`: 8%, `cricket`: 10%, teaching 8%

---

## 7. Difficulty Levels

Difficulty is the primary second-dimension variable in the RNG alongside Language. Each difficulty level has a dedicated generation prompt with worked examples. The structural parameters below define what the generation agent must produce for each level.

### 7.1 Overview

Difficulty controls: number of sessions and turns; density of relevant vs. irrelevant content; directness of the probe vs. the evidence; degree of contradiction and update complexity.

The `test_types_covered` field in the scenario config is not sampled — it is determined emergently by the generation agent based on the difficulty prompt scaffold. A single scenario typically covers multiple test-case types.

### 7.2 Easy

| Parameter              | Value                                                            |
| ---------------------- | ---------------------------------------------------------------- |
| Sessions               | 2–3                                                             |
| Turns per session      | 3–4                                                             |
| Verticals covered      | 1                                                                |
| UCP noise keys         | 0–2                                                             |
| Relevant turn position | Explicit, early in session                                       |
| Noise turns            | 0–1 per session                                                 |
| Updates/contradictions | None                                                             |
| Probe directness       | Direct — probe wording closely echoes the evidence turn's topic |
| Language style         | `clean` preferred                                              |

**Prompt scaffold note:** Generate a scenario where the user explicitly states their facts (location, name, life-stage, preferences) in one or two early turns. The probe asks about something directly related to one of those stated facts within the same or next session. The expected generation delta is a straightforward ADDITION.

### 7.3 Medium

| Parameter              | Value                                                                         |
| ---------------------- | ----------------------------------------------------------------------------- |
| Sessions               | 4–8                                                                          |
| Turns per session      | 5–10                                                                         |
| Verticals covered      | 1–2                                                                          |
| UCP noise keys         | 3–5                                                                          |
| Relevant turn position | Middle of session; not first or last                                          |
| Noise turns            | 2–4 per session                                                              |
| Updates/contradictions | 1–2 partial updates (a field is refined, not wholesale replaced)             |
| Probe directness       | Moderate — probe topic is related but not identical to evidence turn wording |
| Language style         | `latin_mixed` or `native_script_mixed`                                    |

**Prompt scaffold note:** Information relevant to the probe is spread across multiple sessions and UCP keys. One or two facts get refined over time (UPDATE in generation eval). Some irrelevant turns and UCP keys are present but clearly off-topic. The expected retrieval requires synthesising from 2–3 sources.

### 7.4 Hard

| Parameter              | Value                                                                                          |
| ---------------------- | ---------------------------------------------------------------------------------------------- |
| Sessions               | 10–15                                                                                         |
| Turns per session      | 10–20                                                                                         |
| Verticals covered      | 2–4                                                                                           |
| UCP noise keys         | 6+                                                                                             |
| Relevant turn position | Buried — scattered across sessions                                                            |
| Noise turns            | 5+ per session; key facts are adjacent to highly plausible noise                               |
| Updates/contradictions | Multiple — including wholesale contradictions (user changes their mind or seems confused)     |
| Probe directness       | Indirect — requires nuanced inference; probe topic is not obviously connected to the evidence |
| Language style         | `noisy` or `latin_mixed` with cross-lingual mismatch                                       |

**Prompt scaffold note:** The user's stated preferences and facts evolve significantly across sessions, including wholesale contradictions (early statement is later explicitly reversed). The probe requires indirect reasoning — the connection between the probe and the relevant evidence is non-obvious. Several plausible but incorrect memories exist as traps in the memory bank.
