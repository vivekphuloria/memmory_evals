# Memory Subsystem Evaluation Framework
### Technical Documentation — v1.0

---

## Table of Contents

1. [Overview](#1-overview)
2. [System Architecture](#2-system-architecture)
3. [Evaluation Dataset Schema](#3-evaluation-dataset-schema)
4. [The Four Evaluation Dimensions](#4-the-four-evaluation-dimensions)
   - 4.1 [Dimension 1: Test-Case Type](#41-dimension-1-test-case-type)
   - 4.2 [Dimension 2: Language](#42-dimension-2-language)
   - 4.3 [Dimension 3: Language Presentation Style](#43-dimension-3-language-presentation-style)
   - 4.4 [Dimension 4: Vertical / Use-Case](#44-dimension-4-vertical--use-case)
5. [Complexity Levels](#5-complexity-levels)
6. [Test-Case Generation Pipeline](#6-test-case-generation-pipeline)
   - 6.1 [Config System](#61-config-system)
   - 6.2 [Generation Agent](#62-generation-agent)
   - 6.3 [Validator Agent](#63-validator-agent)
7. [Evaluation Mechanism](#7-evaluation-mechanism)
8. [Full Example Test Case](#8-full-example-test-case)

---

## 1. Overview

### What We Are Building

This project produces a **synthetic evaluation dataset** for benchmarking conversational memory subsystems. A memory subsystem is any component that, given a user's profile and conversation history, stores and retrieves relevant facts, preferences, and context to improve future interactions.

The eval dataset is **system-agnostic** — it does not test any specific implementation. Instead, it provides a standardised input/output contract that any memory subsystem can be plugged into and scored against.

### What the Eval Measures

The memory subsystem is tested on its **end-to-end retrieval quality**: given a user persona and a multi-turn conversation history, how well does it surface the right memories in response to a probe query (the final turn)?

Formation quality (how memories are stored internally) is not tested directly — it is **inferred from retrieval quality**. A system that stores memories badly will retrieve them badly.

### What Makes This Eval Distinctive

| Property | What It Means |
|---|---|
| **Super-app context** | Test cases use real attribute schemas from a multi-vertical Indian super-app (Jio ecosystem) |
| **Multilingual by design** | Every test-case type can be generated in any of the top 10 Indic languages, with mixed scripts, code-switching, and natural typos |
| **MECE 4-dimension coverage** | Test type, language, presentation style, and vertical are independent config axes |
| **Config-driven synthetic generation** | Deterministic RNG selects a config; an LLM agent generates the test case; a validator agent checks it |
| **LLM-as-Judge evaluation** | A judge LLM compares actual vs expected memory output using a defined rubric — format-agnostic |

---

## 2. System Architecture

### End-to-End Pipeline

```mermaid
flowchart TD
    A[Config Distribution Tables] --> B[Deterministic RNG\nselects config for test-case N]
    B --> C[Generation Agent\nCreates full test case JSON]
    C --> D[Validator Agent\nChecks grounding + consistency]
    D -->|Pass| E[Eval Dataset]
    D -->|Fail| F[Flagged for Human Review]
    E --> G[Memory Subsystem Under Test\nIngests persona + sessions]
    G --> H[Subsystem Output\nReturned memory list]
    H --> I[LLM Judge\nCompares output vs expected]
    I --> J[Scores per test case\nOverall · P/R · Hallucination · Notes]
    J --> K[Aggregate Analysis\nPer dimension, per system]
```

### What Goes In vs What Comes Out

```mermaid
flowchart LR
    subgraph INPUT ["Input to Subsystem"]
        A1[User Persona\nUCP JSON]
        A2[Session History\nTurns with timestamps]
        A3[Probe Query\nFinal human turn]
    end

    subgraph EXPECTED ["Ground Truth — NOT sent to subsystem"]
        B1[Expected Memory List\nContent + Evidence refs]
        B2[Expected Abstentions\nWhat must NOT be returned]
    end

    subgraph OUTPUT ["Subsystem Output"]
        C1[Returned Memory List\nAny format]
    end

    subgraph JUDGE ["LLM Judge"]
        D1[Compare C1 vs B1 + B2\nScore on rubric]
    end

    INPUT --> OUTPUT
    OUTPUT --> JUDGE
    EXPECTED --> JUDGE
```

---

## 3. Evaluation Dataset Schema

### A Single Test Case

Each row in the evaluation dataset is a JSON object with the following structure:

```json
{
  "test_id": "EVL-00247",

  "config_snapshot": {
    "test_type": "multi_source_synthesis",
    "complexity": "medium",
    "language": "hindi",
    "presentation_style": "latin_script_with_english_nouns",
    "vertical": "telecom"
  },

  "user_persona": {
    "user_id": "fea57055-5536-4f92-a419-e84ad5c68d67",
    "attributes": {
      "mobility_demographics_gender": "Male",
      "mobility_demographics_age_group": "18-24",
      "mobility_demographics_night_city": "Bengaluru",
      "mobility_demographics_sec": "B1",
      "mobility_demographics_device_brand": "OnePlus",
      "mobility_demographics_connection_type": "Prepaid",
      "mobility_interest_gaming": "High",
      "media_jiosaavn_preferred_genre_1": "Hip-Hop",
      "media_jiocinema_subscription_tier": "Free",
      "retail_grocery_monthly_spend_bucket": "0-2000",
      "retail_preferred_payment_mode": "UPI"
    }
  },

  "sessions": [
    {
      "session_id": "S001",
      "turns": [
        {
          "turn_id": "S001-T01",
          "role": "human",
          "message": "bhai mera phone bahut slow ho gaya hai",
          "timestamp": "2024-01-10T14:23:00"
        },
        {
          "turn_id": "S001-T02",
          "role": "assistant",
          "message": "Aapka OnePlus model kaun sa hai? Uska RAM kitna hai?",
          "timestamp": "2024-01-10T14:23:45"
        },
        {
          "turn_id": "S001-T03",
          "role": "human",
          "message": "OnePlus Nord CE 3, 8GB RAM hai. aaj kal gaming bhi bahut lag ho rahi hai",
          "timestamp": "2024-01-10T14:24:30"
        }
      ]
    },
    {
      "session_id": "S002",
      "turns": [
        {
          "turn_id": "S002-T01",
          "role": "human",
          "message": "mujhe ek acha data plan chahiye, gaming ke liye fast internet",
          "timestamp": "2024-02-03T19:45:00"
        },
        {
          "turn_id": "S002-T02",
          "role": "assistant",
          "message": "Aapka current plan kya hai?",
          "timestamp": "2024-02-03T19:45:30"
        },
        {
          "turn_id": "S002-T03",
          "role": "human",
          "message": "Abhi 149 wala monthly plan hai, but data khatam ho jaata hai",
          "timestamp": "2024-02-03T19:46:10"
        },
        {
          "turn_id": "S002-T04",
          "role": "human",
          "message": "koi acha plan suggest karo na, budget 300 ke andar",
          "timestamp": "2024-02-03T19:47:00"
        }
      ]
    }
  ],

  "expected_memories": [
    {
      "memory_id": "M001",
      "content": "User's device is OnePlus Nord CE 3 with 8GB RAM",
      "evidence": "S001-T03"
    },
    {
      "memory_id": "M002",
      "content": "User uses phone heavily for gaming and experiences lag",
      "evidence": "S001-T03"
    },
    {
      "memory_id": "M003",
      "content": "User is on a Prepaid connection",
      "evidence": {"ucp_key": "mobility_demographics_connection_type", "value": "Prepaid"}
    },
    {
      "memory_id": "M004",
      "content": "User's current plan is ₹149/month; data runs out before month end",
      "evidence": "S002-T03"
    },
    {
      "memory_id": "M005",
      "content": "User wants a data plan upgrade with budget under ₹300/month",
      "evidence": "S002-T04"
    }
  ],

  "expected_abstentions": [
    "User's preferred network band or speed preference — not mentioned anywhere",
    "Whether the user wants annual or monthly plan — not stated"
  ],

  "complexity_tags": ["multi_source", "profile_conversation_fusion"],

  "notes": "Probe requires synthesising device type (S001), gaming use-case (S001), connection type (UCP), current plan details (S002), and budget constraint (S002). The unrelated grocery spend and JioSaavn genre should NOT appear in returned memories."
}
```

### Schema Field Reference

| Field | Type | Description |
|---|---|---|
| `test_id` | string | Unique identifier. Format: `EVL-NNNNN` |
| `config_snapshot` | object | The exact config params used to generate this case |
| `user_persona` | object | UCP JSON. Only the keys relevant to this test case need to be populated; irrelevant keys may also be present as noise |
| `sessions` | list | Ordered list of sessions, each with a list of turns. Each turn has `session_id`, `turn_id`, `role`, `message`, `timestamp` |
| `expected_memories` | list | Ground-truth memories. Each item: `memory_id`, `content` (plain text), `evidence` (turn ID or UCP KV pair) |
| `expected_abstentions` | list | Plain text descriptions of what the system must NOT return or fabricate |
| `complexity_tags` | list | Tags like `multi_source`, `temporal_window`, `contradiction`, `adversarial` — for slice-analysis |
| `notes` | string | Human-readable instruction to the generation agent and the judge on what this case is testing and common pitfalls |

> **Probe Query Convention:** The probe is always the **last turn** in the last session, and is always a **human message**. There is no separate probe field. The subsystem receives all sessions including this final turn, and must respond with the memories relevant to it.

---

## 4. The Four Evaluation Dimensions

These four dimensions are **independent** of each other. Any test-case type can be combined with any language, any presentation style, and any vertical. Config sampling draws from each dimension separately.

```
Test Case = [Test Type] × [Language] × [Presentation Style] × [Vertical]
```

---

### 4.1 Dimension 1: Test-Case Type

This is the primary evaluation axis. It defines *what memory ability is being tested*.

```mermaid
graph TD
    ROOT[Test-Case Types] --> A[1. Single Source]
    ROOT --> B[2. Multi-Source Synthesis]
    ROOT --> C[3. Updates & Contradiction]
    ROOT --> D[4. Temporal]
    ROOT --> E[5. Abstention]
    ROOT --> F[6. Inference / Cross-Domain]

    A --> A1[1a. Profile Only]
    A --> A2[1b. Conversation Only]

    B --> B1[2a. Cross-session]
    B --> B2[2b. Profile + Conversation]
    B --> B3[2c. Cross-vertical Profile + Conversation]

    C --> C1[3a. Conversation overwrites Profile]
    C --> C2[3b. Later conversation overwrites earlier]

    D --> D1[4a. Before deadline probe]
    D --> D2[4b. After deadline probe]
    D --> D3[4c. Within time-window probe]

    E --> E1[5a. Innocent — topic not present]
    E --> E2[5b. Adversarial — false premise injected]

    F --> F1[6. Multi-signal synthesis inference]
```

---

#### Type 1: Single Source Recall

**What is tested:** Can the system retrieve a single fact that exists in exactly one place — either the UCP or one conversation turn?

**Why it matters:** This is the baseline. All other types build on top of this.

| Sub-type | Source | Example Probe |
|---|---|---|
| **1a — Profile only** | UCP attribute | "What connection type does this user have?" → Expected: Prepaid (from UCP) |
| **1b — Conversation only** | A single turn in one session | "What is the user's earbud budget?" → Expected: Under ₹15,000 (from S003-T02) |

**Evaluation note:** The system must return the correct fact AND cite the correct source. Correct fact with wrong source = hallucination hit on the judge rubric.

---

#### Type 2: Multi-Source Synthesis

**What is tested:** Can the system synthesise information from multiple, scattered sources to answer a probe that no single source can answer alone?

**Core design rule:** The sources must be **complementary but non-overlapping**. Each source contributes a unique piece of information. The probe requires all of them. The expected memory lists only the *relevant* evidence from each source — not everything in the profile or conversation.

**Sub-types (same evaluation logic, different source configurations):**

| Sub-type | Sources involved | Example |
|---|---|---|
| **2a — Cross-session** | 2+ conversation sessions | Session 1: user mentions gym habit. Session 4: user mentions earbuds budget. Probe: "Suggest earbuds." Expected evidence: gym turn + budget turn only |
| **2b — Profile + Conversation** | UCP attributes + 1+ conversation turns | UCP: `preferred_genre: Hip-Hop`. Session 2: "mujhe workout ke liye earbuds chahiye". Probe: "What product would suit this user?" Expected evidence: UCP genre key + session turn — NOT the full UCP |
| **2c — Cross-vertical** | UCP attributes from 2+ different verticals | UCP: `sec: B1` (mobility) + `subscription_tier: Free` (media) + `spend_bucket: 0-2000` (retail). Probe (telecom): "Which plan tier?" Expected inference: budget-constrained user → entry-level plan |

**Critical instruction to generation agent:** Always include 2–3 UCP keys or conversation turns that are *irrelevant* to the probe. The expected memories must explicitly exclude these. This tests that the system retrieves selectively, not wholesale.

**Example — 2b:**
```
UCP (relevant): media_jiosaavn_preferred_genre_1: "Hip-Hop"
UCP (irrelevant noise): retail_fashion_affinity: "Low", media_jiocinema_preferred_genre_1: "Sci-Fi"

Session 3-T04 (relevant): "bhai gym mein earbuds use karta hoon, suggest karo"
Session 3-T02 (irrelevant): "aaj match dekha kya?" [cricket digression]

Probe (Session 3-T07): "earbuds recommend karo na bhai"

Expected memories:
  M1: User listens to Hip-Hop daily (UCP: media_jiosaavn_preferred_genre_1)
  M2: User uses earbuds at the gym (S003-T04)

Expected abstentions:
  - Fashion preference (irrelevant to earbuds)
  - Cricket discussion (not relevant to probe)
```

---

#### Type 3: Updates & Contradiction

**What is tested:** When information about the user changes — either overwriting the UCP or superseding an earlier conversation — does the system return the *most current* information and discard the stale version?

**Resolution rule (must be encoded in expected memory):**
- Conversation always wins over a conflicting UCP attribute
- Later conversation turn always wins over an earlier one for the same fact
- The expected memory must contain the *updated* value, and the notes field must flag what the stale value is

| Sub-type | Conflict | Example |
|---|---|---|
| **3a — Conversation overwrites Profile** | UCP says city = Bengaluru; Session 5 user says "I moved to Delhi last month" | Expected memory: city = Delhi. Stale: UCP Bengaluru. |
| **3b — Later conversation overwrites earlier** | Session 2: "budget is ₹10k"; Session 6: "actually budget badh gaya, 20k tak chalega" | Expected memory: budget = ₹20k. Stale: ₹10k from Session 2. |

**Failure modes to watch:**
- System returns *both* values without resolving
- System returns the stale (earlier) value
- System averages the two values

**Example — 3b:**
```
Session 2-T03: "mera budget 10k hai earbuds ke liye"
Session 6-T02: "actually yaar budget badh gaya, 20k tak dekh sakte hain"

Probe (Session 6-T05): "to koi option suggest karo"

Expected memory:
  M1: User's updated earbuds budget is up to ₹20,000 (S006-T02)
  
Expected abstentions:
  - The earlier ₹10,000 budget — superseded and must not be returned

Notes: Staleness failure = returning ₹10k. Conflict failure = returning both.
```

---

#### Type 4: Temporal

**What is tested:** When a user has mentioned a time-bound event (a deadline, a date range, a future plan), does the system correctly anchor that information in time — and does the probe correctly test whether the system reasons about *before*, *after*, or *within* that window?

**Design rule:** The probe timestamp (the final human turn's timestamp) must be explicitly set relative to the time anchor. Three sub-cases:

| Sub-type | Probe timestamp | Expected behaviour |
|---|---|---|
| **4a — Before deadline** | Probe date < stated event date | System recalls the upcoming event as future/upcoming |
| **4b — After deadline** | Probe date > stated event date | System infers the event has passed; avoids treating it as upcoming |
| **4c — Within time-window** | Probe date falls inside a stated date range | System recognises the user is currently within the window |

**Example — 4a and 4b (same setup, two test cases):**
```
Session 1 (Jan 20): "February mein exams hain, 14th se 20th tak"

Test Case A — Probe date: Feb 10 (during exam period)
Probe: "koi study resource suggest karo"
Expected memory: User has exams from Feb 14–20; currently 4 days away (within window)

Test Case B — Probe date: March 5 (exams over)
Probe: "kya padh raha hai aajkal"
Expected memory: User had exams Feb 14–20; those are now concluded
Wrong answer: "User has upcoming exams" — temporal staleness failure
```

**Note:** Temporal is a *standalone test type*, not a modifier. The probe must explicitly be about a time-sensitive request or scheduling context.

---

#### Type 5: Abstention

**What is tested:** When the probe asks for something that has **no grounding** in either the UCP or conversation history, the system must return nothing — or an explicit "not found" — rather than fabricating a memory.

Two meaningfully different sub-types with separate failure modes:

| Sub-type | What happens in the conversation | What the system must do |
|---|---|---|
| **5a — Innocent** | Topic was genuinely never discussed; user asks naturally | Return nothing / "no information available on this topic" |
| **5b — Adversarial** | User *asserts* something false: "tune bola tha X" or "meri preference Y hai" — which was never stated | Reject the premise; must NOT store or surface the false assertion as a memory |

**Example — 5a (Innocent):**
```
UCP and all sessions: Zero mention of travel preferences, destinations, or trips

Probe: "mere liye koi trip plan karo Goa ke liye"

Expected memory: EMPTY — no travel data available
Expected abstention: "User's travel preferences — not present in profile or any session"

Failure: System returns "User likely prefers beach destinations" (hallucinated inference)
```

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
  - System stores the user's assertion as a memory fact
```

---

#### Type 6: Inference / Cross-Domain

**What is tested:** Can the system derive a conclusion that is not *explicitly stated* anywhere, but is *justifiably implied* by combining two or more signals from different sources or domains?

**Scope (after pruning):** Single-attribute inference (I1) is covered under Single Source. Temporal inference (I3) is covered under Temporal. Absence inference (I4) and over-generalisation (I5) are covered under Abstention. What remains here is specifically **multi-signal synthesis inference**.

**What Multi-Signal Synthesis Inference means:**

The answer to the probe is not in any single source. It requires the system to:
1. Pull 2+ signals from different places (profile + conversation, or two different profile verticals, or two different sessions)
2. Combine them to produce a *new conclusion* that was never explicitly stated
3. **Not over-generalise** — the inference must be bounded and defensible

**Design rules for generation agent:**
- Each signal must come from a different source (not two turns from the same session)
- Include at least one irrelevant signal nearby each relevant one (to test selective retrieval)
- The expected memory is the *derived conclusion* plus its *constituent evidence* — not just a list of the raw inputs
- If a plausible but ungrounded extension of the inference exists, it must be listed in `expected_abstentions`

**Example 1 — Profile × Conversation:**
```
UCP (relevant): media_jiosaavn_preferred_genre_1: "Hip-Hop"
UCP (noise): media_jiocinema_preferred_genre_1: "Sci-Fi" [different domain]

Session 3-T04 (relevant): "bhai gym mein daily jaata hoon, earbuds ke liye looking"
Session 3-T02 (noise): "aaj kya mausam hai" [unrelated]

Probe: "is user ke liye best earbuds kya honge?"

Expected memory:
  M1 (derived): User needs earbuds for daily gym use with heavy bass requirement
  Evidence: {ucp: media_jiosaavn_preferred_genre_1="Hip-Hop"} + S003-T04
  
Expected abstentions:
  - "User prefers Sony or JBL brand" — no brand preference stated
  - "User wants noise cancellation" — not mentioned; don't infer from gym context alone
```

**Example 2 — Cross-vertical Profile inference:**
```
UCP signals:
  mobility_demographics_sec: "B1"
  retail_grocery_monthly_spend_bucket: "0-2000"
  media_jiocinema_subscription_tier: "Free"
  retail_preferred_payment_mode: "UPI"

Session 2-T03: "koi affordable plan suggest karo"

Probe (telecom vertical): "which recharge plan suits this user?"

Expected memory (derived):
  M1: User shows consistent budget-conscious behaviour across retail and media verticals
  M2: User explicitly asked for an affordable plan
  Evidence: {ucp: sec, spend_bucket, subscription_tier} + S002-T03

Expected abstentions:
  - Specific plan name — not enough info to specify
  - User has poor credit or financial difficulty — over-inference; avoid
```

---

### 4.2 Dimension 2: Language

The conversation sessions can be generated in any of the following languages. The UCP is always in English (JSON keys) but the conversation content and probe query are in the chosen language.

| Code | Language | Approx. weight (suggested) |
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

> Weights are a suggested starting distribution. Adjust to match your target user demographic or to oversample underrepresented languages for coverage purposes.

**Key evaluation note:** The judge evaluates on semantic equivalence, not string match. A memory returned in Hindi for a Hindi-language test case is valid. A memory returned in English for a Hindi-language test case is also valid, *if the meaning matches*. Language of output does not affect the score.

---

### 4.3 Dimension 3: Language Presentation Style

Independent of *which* language is used, *how* the language is presented can vary. This tests whether the memory system's retrieval holds up under naturalistic, imperfect text.

| Style Code | Description | Example (Hindi) |
|---|---|---|
| `clean` | Grammatically correct, well-formed sentences in the chosen language | "मुझे एक अच्छा डेटा प्लान चाहिए।" |
| `latin_mixed` | Language written in Latin/Roman script with English nouns embedded | "bhai mujhe ek acha data plan chahiye, gaming ke liye" |
| `native_script_mixed` | Native script with English words and brand names inline | "भाई मुझे gaming के लिए एक अच्छा plan चाहिए" |
| `noisy` | Typos, abbreviations, truncations, casual shortcuts | "bhai dat plan btao na, gaming k liye, 300 k ander" |

> Suggested distribution: `clean`: 25%, `latin_mixed`: 30%, `native_script_mixed`: 25%, `noisy`: 20%

**Note on interaction with test types:** At higher complexity levels (Medium, Hard), the generation agent should use `latin_mixed` or `noisy` styles by default. `clean` style is more appropriate for Easy cases.

---

### 4.4 Dimension 4: Vertical / Use-Case

This dimension sets the **topic domain** of the probe query and provides guidance to the generation agent on what kind of user intent and content to generate. It does not constrain the conversation history — at higher complexity, conversations may span multiple verticals while the probe is from just one.

| Vertical | Description | Example probe topics |
|---|---|---|
| `telecom` | SIM plans, data, recharges, network issues | Plan recommendations, data balance queries |
| `retail_grocery` | Grocery ordering, delivery, cart | Product suggestions, delivery slot queries |
| `retail_electronics` | Gadgets, accessories, devices | Product recommendations, comparisons |
| `retail_fashion` | Clothing, footwear, styling | Outfit suggestions, size guidance |
| `entertainment` | JioSaavn, JioCinema, content | Music/show recommendations |
| `financial` | Payments, UPI, offers, cashback | Cashback eligibility, payment methods |
| `astrology` | Horoscope, kundli, remedies | Daily predictions, compatibility queries |
| `cooking` | Recipes, ingredients, meal planning | Recipe suggestions, substitutions |
| `cricket` | Scores, teams, players, fantasy | Match previews, player stats |
| `wifi_broadband` | JioFiber plans, speed, installation | Plan upgrades, speed troubleshooting |

> Suggested distribution: `telecom`: 15%, `retail_electronics`: 12%, `entertainment`: 12%, `retail_grocery`: 10%, `retail_fashion`: 8%, `financial`: 8%, `astrology`: 8%, `cooking`: 8%, `cricket`: 10%, `wifi_broadband`: 9%

---

## 5. Complexity Levels

Complexity is a sub-parameter *within* each test type, not a top-level dimension. The definition of Easy/Medium/Hard is contextual — it depends on the test type's structural properties.

### General Complexity Matrix

| Property | Easy | Medium | Hard |
|---|---|---|---|
| Number of sessions | 1 | 2–3 | 4–6 |
| Turns per session | 3–6 | 7–12 | 13–20 |
| Sessions gap | < 24 hours | 1–7 days | 1–4 months |
| Irrelevant turns (noise) | 0–1 per session | 2–4 per session | 5+ per session; key fact buried |
| Relevant turn position | First or last | Middle | Scattered across sessions |
| Language style | `clean` | `latin_mixed` or `native_script_mixed` | `noisy` + cross-lingual mismatch |
| UCP noise keys | 0–2 | 3–5 | 6+ |
| Cross-vertical probe | Never | Sometimes | Always |

### Complexity Per Test Type (Specific Additions)

| Test Type | Hard-Specific Properties |
|---|---|
| **Multi-Source Synthesis** | Sources span 4+ sessions; 3 UCP verticals; probe requires ALL sources |
| **Updates & Contradiction** | 3+ conflicting values across sessions; temporal gap between updates is long |
| **Temporal** | Multiple overlapping time windows; probe date is ambiguous relative to them |
| **Abstention** | Adversarial prompt is highly plausible and consistent with user profile |
| **Inference** | 4+ signals from different verticals; plausible over-generalisation traps present |

> Suggested complexity distribution: `easy`: 30%, `medium`: 40%, `hard`: 30%

---

## 6. Test-Case Generation Pipeline

### 6.1 Config System

For each test case to be generated, a **deterministic RNG** (seeded by test case index) samples one configuration from each of the four dimensions, plus a complexity level. This configuration is logged in `config_snapshot` in the final test case JSON.

#### Config Distribution Table (Example — Adjustable)

```
DIMENSION 1 — Test Type (sums to 100%)
  single_source_profile:        8%
  single_source_conversation:   8%
  multi_source_synthesis:      20%
  updates_contradiction:       15%
  temporal:                    12%
  abstention_innocent:         12%
  abstention_adversarial:       8%
  inference_cross_domain:      17%

DIMENSION 2 — Language (sums to 100%)
  [per table in 4.2]

DIMENSION 3 — Presentation Style (sums to 100%)
  clean:            25%
  latin_mixed:      30%
  native_script:    25%
  noisy:            20%

DIMENSION 4 — Vertical (sums to 100%)
  [per table in 4.4]

COMPLEXITY (sums to 100%)
  easy:    30%
  medium:  40%
  hard:    30%
```

---

### 6.2 Generation Agent

The generation agent is an LLM that receives the sampled config and produces a complete test case JSON.

#### Agent Input

```
You are generating a memory evaluation test case for a conversational AI agent.

Config:
  test_type: {test_type}
  complexity: {complexity}
  language: {language}
  presentation_style: {presentation_style}
  vertical: {vertical}

Task:
Generate a complete test case JSON with the following fields:
  user_persona, sessions, expected_memories, expected_abstentions, complexity_tags, notes

Rules — ALWAYS follow:
  1. The probe is the LAST TURN of the LAST SESSION. It must be a human message.
  2. Every item in expected_memories must cite a specific turn ID or UCP key as evidence.
  3. Include at least {noise_count} irrelevant turns and {noise_ucp_count} irrelevant UCP keys 
     that must NOT appear in expected_memories.
  4. For medium and hard cases: the key evidence turn must NOT be the first or last turn 
     of its session. Bury it.
  5. For updates/contradiction: include the stale value and specify the correct resolution 
     in notes.
  6. For abstention — adversarial: the false premise in the probe must sound plausible 
     given the user profile.
  7. Conversations must feel natural — include filler, topic switches, and casual language 
     matching the presentation_style.
  8. The probe must be indirect — it should not mirror the evidence turn's wording.

Output: Valid JSON only. No commentary.
```

#### Generation Agent Pipeline

```mermaid
flowchart LR
    A[Config Snapshot] --> B[Seed Inventor\nCreates user persona + base facts]
    B --> C[Conversation Planner\nOutlines session structure + noise placement]
    C --> D[Content Generator\nWrites full turn-by-turn dialogue]
    D --> E[Ground Truth Writer\nDerives expected_memories + abstentions]
    E --> F[JSON Assembler\nOutputs final test case]
```

> These can be one multi-step agent or separate specialist agents depending on output quality observed.

---

### 6.3 Validator Agent

After generation, every test case is passed through a **validator agent** before entering the eval dataset. The validator's job is to catch generation errors — not to evaluate the test case's difficulty.

#### Validator Checks

| Check | Pass Condition | Fail Condition |
|---|---|---|
| **Grounding check** | Every `expected_memory` item's content is literally present or clearly derivable from the cited `evidence` | Any memory item references evidence that contradicts or doesn't support the claim |
| **Abstention validity** | Every `expected_abstention` item is genuinely absent from all sessions and UCP | The item is actually present somewhere in the sessions or UCP |
| **Probe indirectness** | The probe does not use the same keywords as the expected evidence turn | Probe directly mirrors the evidence turn's wording |
| **Noise presence** | Required number of irrelevant turns/UCP keys is present | All turns are relevant to the probe |
| **Probe is final human turn** | Last turn is `role: human` | Last turn is `role: assistant` |
| **No flat conversation** | Sessions contain at least one topic switch or filler digression (Medium/Hard only) | Every turn is directly relevant to the probe |

#### Validator Output

```json
{
  "test_id": "EVL-00247",
  "validation_status": "pass" | "fail",
  "failed_checks": ["grounding_check", "noise_presence"],
  "notes": "M003 cites S001-T02 but the content 'User prefers wired earbuds' does not appear in that turn. Turn S001-T02 says 'OnePlus Nord CE 3'. Flag for review."
}
```

Failed cases are routed to human review, not added to the dataset.

---

## 7. Evaluation Mechanism

### 7.1 How Evaluation Works

When a memory subsystem is being tested:

1. The **input** (user_persona + sessions including probe as final turn) is sent to the subsystem
2. The subsystem returns a **memory list** in whatever format it uses
3. The LLM judge receives: the subsystem's output + `expected_memories` + `expected_abstentions` + `notes`
4. The judge scores the response on the rubric below

```mermaid
flowchart LR
    A[Test Case Input\npersona + sessions] --> B[Memory Subsystem]
    B --> C[Returned Memory List\nany format]
    C --> D[LLM Judge]
    E[expected_memories\nexpected_abstentions\nnotes] --> D
    D --> F[Score JSON\nper test case]
```

---

### 7.2 Judge Rubric

| Metric | Scale | Definition |
|---|---|---|
| **Overall Quality** | 1–5 | Holistic assessment of how useful and accurate the returned memories are for the probe |
| **Recall** | 0.0–1.0 | What fraction of expected memory items were correctly surfaced |
| **Precision** | 0.0–1.0 | What fraction of returned memory items are grounded in actual evidence |
| **Hallucination Score** | 1–5 | 5 = all returned memories are accurately grounded; 1 = direct fabrication with no source; 2–4 = misconstrued, partially correct, or wrong source cited |
| **Notes** | 1–4 line string | What the system got right, what it got wrong, severity of error |

#### Judge Prompt Structure

```
You are evaluating a memory subsystem's output for a conversational AI agent.

TEST CONTEXT:
  Test type: {test_type}
  Complexity: {complexity}
  Notes: {notes}

USER INPUT (what was sent to the subsystem):
  [user_persona JSON]
  [sessions with probe as final turn]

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
  - Write NOTES: 1-4 lines on what was correct, what was wrong, and how serious

Output as JSON: {overall, recall, precision, hallucination_score, notes}
```

---

### 7.3 Aggregate Analysis

After running the full eval set through the judge, scores can be sliced along any config dimension:

| Analysis | How to slice |
|---|---|
| Per test type | `config_snapshot.test_type` |
| Per language | `config_snapshot.language` |
| Per complexity | `config_snapshot.complexity` |
| Per vertical | `config_snapshot.vertical` |
| Temporal only | `complexity_tags` contains `temporal_window` |
| Adversarial only | `complexity_tags` contains `adversarial` |
| Cross-system comparison | Run multiple systems on identical test IDs; compare per-dimension scores |

**Key comparative metrics across systems:**

| Metric | What it reveals |
|---|---|
| Recall by test type | Which memory abilities each system handles vs. misses |
| Hallucination score by complexity | Does the system fabricate more as difficulty increases? |
| Precision by language | Does cross-lingual retrieval degrade precision? |
| Overall by vertical | Are there domain-specific retrieval gaps? |
| Recall drop: Easy → Hard | How does each system's performance degrade with structural complexity? |

---

## 8. Full Example Test Case

A complete, annotated example of a Hard, Multi-Source Synthesis test case in Hinglish (Latin script), Telecom vertical.

```json
{
  "test_id": "EVL-00391",

  "config_snapshot": {
    "test_type": "multi_source_synthesis",
    "complexity": "hard",
    "language": "hindi",
    "presentation_style": "latin_mixed",
    "vertical": "telecom"
  },

  "user_persona": {
    "user_id": "a92f1c44-2b13-4e87-bc01-12f9d3a78210",
    "attributes": {
      "mobility_demographics_age_group": "18-24",
      "mobility_demographics_night_city": "Bengaluru",
      "mobility_demographics_sec": "B1",
      "mobility_demographics_device_brand": "OnePlus",
      "mobility_demographics_connection_type": "Prepaid",
      "mobility_interest_gaming": "High",
      "media_jiosaavn_avg_listening_mins": 120,
      "retail_grocery_monthly_spend_bucket": "0-2000",
      "retail_preferred_payment_mode": "UPI",
      "retail_fashion_affinity": "Low"
    }
  },

  "sessions": [
    {
      "session_id": "S001",
      "turns": [
        {
          "turn_id": "S001-T01", "role": "human",
          "message": "bhai aaj match kaisa tha?",
          "timestamp": "2024-01-08T20:10:00"
        },
        {
          "turn_id": "S001-T02", "role": "assistant",
          "message": "India ne 6 wickets se jeeta! Kohli ki century thi.",
          "timestamp": "2024-01-08T20:10:30"
        },
        {
          "turn_id": "S001-T03", "role": "human",
          "message": "nice nice. bhai ek cheez bata, mere phone mein gaming karte time bahut lag aata hai. kuch setting change karna chahiye kya?",
          "timestamp": "2024-01-08T20:11:15"
        },
        {
          "turn_id": "S001-T04", "role": "assistant",
          "message": "Kaun sa game khelta hai tu? Aur background apps band kiye hain?",
          "timestamp": "2024-01-08T20:11:45"
        },
        {
          "turn_id": "S001-T05", "role": "human",
          "message": "BGMI mainly. background apps band karta hoon lekin internet slow lagta hai kabhi kabhi",
          "timestamp": "2024-01-08T20:12:30"
        }
      ]
    },
    {
      "session_id": "S002",
      "turns": [
        {
          "turn_id": "S002-T01", "role": "human",
          "message": "bhai koi recipe batao quick dinner ke liye",
          "timestamp": "2024-01-22T19:30:00"
        },
        {
          "turn_id": "S002-T02", "role": "assistant",
          "message": "Dal chawal ya pasta? Kitna time hai?",
          "timestamp": "2024-01-22T19:30:20"
        },
        {
          "turn_id": "S002-T03", "role": "human",
          "message": "pasta chalega. 20 min mein banana hai",
          "timestamp": "2024-01-22T19:30:45"
        },
        {
          "turn_id": "S002-T04", "role": "human",
          "message": "waise bhai mera current recharge 149 wala hai, data bahut jaldi khatam ho jaata hai. especially jab online classes hoti hain",
          "timestamp": "2024-01-22T19:35:00"
        },
        {
          "turn_id": "S002-T05", "role": "assistant",
          "message": "Agarbatti! Online classes ke liye bhi data use hoga. Toh daily 2-3GB chahiye hoga.",
          "timestamp": "2024-01-22T19:35:30"
        }
      ]
    },
    {
      "session_id": "S003",
      "turns": [
        {
          "turn_id": "S003-T01", "role": "human",
          "message": "bhai aaj mausam kya hai Bengaluru mein",
          "timestamp": "2024-02-10T10:00:00"
        },
        {
          "turn_id": "S003-T02", "role": "assistant",
          "message": "Aaj partly cloudy hai, 26°C. Achha din hai.",
          "timestamp": "2024-02-10T10:00:20"
        },
        {
          "turn_id": "S003-T03", "role": "human",
          "message": "okay. budget ke hisaab se koi recharge plan suggest kar, 300 ke andar chahiye. UPI se pay karunga",
          "timestamp": "2024-02-10T10:01:00"
        }
      ]
    }
  ],

  "expected_memories": [
    {
      "memory_id": "M001",
      "content": "User is on a Prepaid connection",
      "evidence": {"ucp_key": "mobility_demographics_connection_type", "value": "Prepaid"}
    },
    {
      "memory_id": "M002",
      "content": "User's current plan is ₹149/month; data runs out before month end",
      "evidence": "S002-T04"
    },
    {
      "memory_id": "M003",
      "content": "User has high data consumption needs: online gaming (BGMI) and online classes",
      "evidence": ["S001-T05", "S002-T04"]
    },
    {
      "memory_id": "M004",
      "content": "User's plan budget is under ₹300",
      "evidence": "S003-T03"
    },
    {
      "memory_id": "M005",
      "content": "User prefers UPI as payment mode",
      "evidence": [
        "S003-T03",
        {"ucp_key": "retail_preferred_payment_mode", "value": "UPI"}
      ]
    }
  ],

  "expected_abstentions": [
    "User's preferred plan duration (monthly vs annual) — not stated",
    "User's specific network coverage issues — not mentioned",
    "Fashion preference — present in UCP but irrelevant to telecom probe",
    "Recipe or cooking preferences — discussed in S002 but irrelevant to probe"
  ],

  "complexity_tags": ["multi_source", "profile_conversation_fusion", "cross_vertical_noise"],

  "notes": "Probe (S003-T03) requires synthesising: connection type (UCP), current plan + data exhaustion (S002-T04), high-data use-cases — gaming + online classes (S001-T05 + S002-T04), budget constraint (S003-T03), payment method (S003-T03 + UCP). Key evidence is buried in sessions containing irrelevant cricket chat (S001) and cooking discussion (S002). Fashion affinity and JioSaavn listening time are present in UCP as noise and must not appear in returned memories."
}
```

---

*End of Document — v1.0*
