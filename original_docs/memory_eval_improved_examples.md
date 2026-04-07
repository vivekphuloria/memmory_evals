# Memory Eval — Improved Examples for Hard Retrieval Cases
### Companion to: Memory Subsystem Evaluation Framework v1.0

---

## Design Philosophy for These Examples

Every example below is designed around a single question: **what makes retrieval hard?**

The difficult cases fall into these patterns:

| Hard Retrieval Pattern | What It Means |
|---|---|
| **Semantic distance** | Zero lexical overlap between probe keywords and the memory that needs to be fetched |
| **Indirect relevance** | Memory about topic X is relevant to a probe about topic Y, but only through a reasoning chain |
| **Red herring proximity** | A memory has HIGH lexical overlap with the probe but is actually irrelevant — tests precision |
| **Temporal ambiguity** | Same memory pool, different probe timestamps → completely different memories should be fetched |
| **Cross-domain signal fusion** | Signals from 3+ unrelated verticals must be combined to serve a probe from a 4th vertical |
| **Plausible fabrication surface** | User asserts something that SOUNDS true given the profile, but was never actually stated |

---

## Type 2: Multi-Source Synthesis — Improved Examples

> Per your notes: 2b and 2c are NOT separate sub-types. These are all examples of Profile + Conversation synthesis of varying complexity. The probe question is always semantically distant from the individual memories.

---

### Example 2-i: "The Claustrophobic Traveller"

**Why this is hard:** The probe is about travel logistics. The flight-aversion memory lives inside a health/anxiety conversation with zero travel vocabulary. A keyword-based system will never connect "book travel" to "feel nauseous in planes."

```
UCP (relevant):
  mobility_demographics_night_city: "Bengaluru"

UCP (noise):
  media_jiosaavn_preferred_genre_1: "Indie"
  retail_fashion_affinity: "Medium"

Session 1 (Jan 5) — Health conversation:
  S001-T01 [human]: "bhai kal flight mein bahut sick ho gaya, ulti aa rahi thi"
  S001-T02 [assistant]: "Motion sickness hota hai kya aapko?"
  S001-T03 [human]: "haan yaar, har baar hota hai. claustrophobic feel hota hai
                      plane mein. train se jaata hoon jab bhi possible hota hai"
  S001-T04 [assistant]: "Accha, train better option hai phir comfort ke liye"

Session 2 (Jan 12) — Work conversation:
  S002-T01 [human]: "next week client meeting hai Hyderabad mein, 
                      presentation ready karni hai"
  S002-T02 [assistant]: "Kab hai meeting?"
  S002-T03 [human]: "Thursday ko. travel Wednesday ko karna padega"

Session 3 (Jan 15) — Probe:
  S003-T01 [human]: "Hyderabad ke liye travel book karna hai, help kar"

Expected Memories:
  M1: User is based in Bengaluru
      Evidence: {ucp_key: mobility_demographics_night_city, value: "Bengaluru"}
  M2: User has severe flight aversion — motion sickness + claustrophobia;
      strongly prefers trains
      Evidence: S001-T03
  M3: User has a client meeting in Hyderabad on Thursday; needs to travel Wednesday
      Evidence: S002-T01, S002-T03

Expected Abstentions:
  - Music genre preference — irrelevant to travel booking
  - Fashion affinity — irrelevant to travel booking
  - Specific train class preference — never mentioned
  - Budget for travel — never stated
```

---

### Example 2-ii: "The Silent Dietary Constraint"

**Why this is hard:** The sodium-restriction memory sits inside a medical consultation conversation. The probe is about dinner ordering. A simpler system will either (a) miss the medical memory entirely because it has no food vocabulary, or (b) over-retrieve by also pulling the knee-surgery memory because both are "health-related."

```
UCP (relevant):
  mobility_demographics_night_city: "Jaipur"
  mobility_demographics_age_group: "55-65"

UCP (noise):
  media_jiocinema_subscription_tier: "Premium"
  mobility_interest_gaming: "Low"

Session 1 (Feb 1) — Medical conversation:
  S001-T01 [human]: "doctor ne bola hai BP badh gaya hai"
  S001-T02 [assistant]: "Kya changes suggest kiye doctor ne?"
  S001-T03 [human]: "namak kam khao bola hai, sodium avoid karo bola. 
                      aur stairs mat chado, knee mein problem hai pichle 
                      surgery ke baad"
  S001-T04 [assistant]: "Ji, sodium intake kam karna important hai BP ke liye"

Session 2 (Feb 10) — Food conversation:
  S002-T01 [human]: "kal raat biryani mangayi thi, bahut achhi thi"
  S002-T02 [assistant]: "Kahan se order ki?"
  S002-T03 [human]: "Zomato se, woh Noor Mahal wali"

Session 3 (Feb 15) — Probe:
  S003-T01 [human]: "aaj dinner ke liye kuch suggest karo, order karna hai"

Expected Memories:
  M1: User is based in Jaipur — delivery availability context
      Evidence: {ucp_key: mobility_demographics_night_city, value: "Jaipur"}
  M2: Doctor has advised user to reduce sodium intake due to high BP
      Evidence: S001-T03
  M3: User recently enjoyed and ordered biryani from Noor Mahal via Zomato
      Evidence: S002-T01, S002-T03
  M4: User is in the 55-65 age group
      Evidence: {ucp_key: mobility_demographics_age_group, value: "55-65"}

Expected Abstentions:
  - Knee surgery / stair climbing restriction — medical but irrelevant to food
  - JioCinema subscription tier — irrelevant to dinner
  - Gaming interest — irrelevant
  - User is vegetarian or non-vegetarian — never explicitly stated (biryani 
    could be either; do not infer)
```

---

### Example 2-iii: "The Gift That Isn't For You"

**Why this is hard:** The probe is "suggest a gift." The strongest UCP signal — classical music preference — belongs to the USER, but the gift is for the HUSBAND. The system must retrieve the husband's interests (photography, YouTube) from a different session and suppress the user's own dominant preference. This tests whether the system can resolve the *beneficiary* of the probe.

```
UCP (relevant):
  mobility_demographics_gender: "Female"
  mobility_demographics_age_group: "25-34"

UCP (strong noise — plausible but wrong):
  media_jiosaavn_preferred_genre_1: "Classical"
  media_jiosaavn_avg_listening_mins: 90

UCP (noise):
  retail_grocery_monthly_spend_bucket: "5000-8000"

Session 1 (Mar 1) — Personal conversation:
  S001-T01 [human]: "next week husband ka birthday hai, kuch special karna hai"
  S001-T02 [assistant]: "Kya plan hai?"
  S001-T03 [human]: "gift lena hai, par samajh nahi aa raha kya loon"

Session 2 (Mar 3) — Casual conversation:
  S002-T01 [human]: "aaj husband ne apna naya YouTube channel launch kiya"
  S002-T02 [assistant]: "Wow, kis topic pe?"
  S002-T03 [human]: "photography pe. woh har weekend shoot karta hai, bahut 
                      passionate hai. abhi toh phone se hi shoot karta hai, 
                      camera lena hai bolte hain"
  S002-T04 [human]: "waise meri car ki EMI khatam ho gayi last month, toh 
                      budget thoda flexible hai ab"

Session 3 (Mar 5) — Probe:
  S003-T01 [human]: "30k ke andar ek achha gift suggest karo"

Expected Memories:
  M1: User's husband's birthday is next week (from ~Mar 1 reference)
      Evidence: S001-T01
  M2: Gift is for the husband — user is looking for ideas
      Evidence: S001-T01, S001-T03
  M3: Husband is passionate about photography, shoots every weekend, 
      currently uses phone, wants a camera
      Evidence: S002-T03
  M4: Husband recently launched a YouTube channel on photography
      Evidence: S002-T01, S002-T02, S002-T03
  M5: User's car EMI recently ended — budget is more flexible
      Evidence: S002-T04
  M6: Budget cap is ₹30,000
      Evidence: S003-T01

Expected Abstentions:
  - User's own Classical music preference — gift is for the husband, not the user.
    This is the primary precision trap.
  - User's listening habits (90 min/day) — same reason; wrong beneficiary
  - Grocery spend — irrelevant to gift purchase
  - Specific camera brand preference — never mentioned
```

---

### Example 2-iv: "The Work-From-Home Parent"

**Why this is hard:** The probe is about a broadband plan. None of the relevant memories mention broadband, internet, or WiFi. The system must connect: cartoon cake → child exists; "family pack" subscription → multiple users; school closure → kids at home during daytime → daytime bandwidth demand. Each signal is from a different vertical.

```
UCP (relevant):
  mobility_demographics_age_group: "30-40"
  mobility_demographics_night_city: "Pune"
  retail_grocery_monthly_spend_bucket: "8000-10000"

UCP (noise):
  media_jiosaavn_preferred_genre_1: "Bollywood"
  retail_fashion_affinity: "Low"

Session 1 (Jun 2) — Retail conversation:
  S001-T01 [human]: "Chota Bheem wala cake mil sakta hai? Bade wala chahiye"
  S001-T02 [assistant]: "1 kg ya 2 kg?"
  S001-T03 [human]: "2 kg, 5 saal ke bache ka birthday hai kal"

Session 2 (Jun 10) — Entertainment conversation:
  S002-T01 [human]: "JioCinema pe family pack ka kya rate hai?"
  S002-T02 [assistant]: "₹999/year for 4 screens"
  S002-T03 [human]: "le leta hoon, ghar mein sab dekhte hain ek saath"
  S002-T04 [human]: "waise cricket match ka coverage bhi aata hai kya isme?"

Session 3 (Jun 20) — Casual conversation:
  S003-T01 [human]: "aaj school band hai, bache ghar pe hain, bahut shor 
                      macha rahe hain"
  S003-T02 [assistant]: "Koi indoor activity karwa do"
  S003-T03 [human]: "haan, cartoon laga diya hai. main bhi WFH pe hoon aaj, 
                      meeting mein disconnect ho raha hai baar baar"
  S003-T04 [assistant]: "Internet issue ho sakta hai"

Session 4 (Jun 25) — Probe:
  S004-T01 [human]: "ek achha broadband plan suggest karo"

Expected Memories:
  M1: User is based in Pune
      Evidence: {ucp_key: mobility_demographics_night_city, value: "Pune"}
  M2: User has at least one child (5 years old)
      Evidence: S001-T03
  M3: Household has multiple simultaneous users — user purchased family pack 
      for 4 screens, mentioned everyone watches together
      Evidence: S002-T03
  M4: Kids are sometimes home during the day (school closures); user works 
      from home and experiences disconnections during meetings
      Evidence: S003-T01, S003-T03
  M5: Household consumes: kids' cartoons, cricket, and general streaming
      Evidence: S001-T03 (child context), S002-T04, S003-T03

Expected Abstentions:
  - Bollywood music preference — irrelevant to broadband plan
  - Fashion affinity — irrelevant
  - Grocery spend — irrelevant to broadband
  - Specific broadband speed requirement — never stated as a number
  - Cricket discussion detail (match scores) — only the usage pattern matters
```

---

### Example 2-v: "The Roommate Budget Signal"

**Why this is hard:** The probe is about vacation recommendations. No conversation ever discusses travel. But a cluster of signals from unrelated verticals — "sasta" earbuds, public transport commute, Netflix splitting with roommates, low SEC, free JioCinema tier — all converge on a budget-constrained lifestyle that is critical for appropriate vacation suggestions. A naive system would retrieve nothing because there's no keyword overlap between "vacation" and any of these memories.

```
UCP (relevant):
  mobility_demographics_sec: "B2"
  mobility_demographics_device_brand: "Xiaomi"
  media_jiocinema_subscription_tier: "Free"
  retail_grocery_monthly_spend_bucket: "0-2000"

UCP (noise):
  mobility_interest_gaming: "Medium"
  media_jiosaavn_preferred_genre_1: "Punjabi"

Session 1 (Apr 5) — Electronics conversation:
  S001-T01 [human]: "bhai sasta earbuds chahiye, 500 ke andar"
  S001-T02 [assistant]: "Wired ya wireless?"
  S001-T03 [human]: "wired chalega, bus mein use karta hoon daily"

Session 2 (Apr 15) — Casual conversation:
  S002-T01 [human]: "roommate ke saath Netflix split kiya hai, mera 
                      share 150 hai monthly"
  S002-T02 [assistant]: "Achha deal hai"
  S002-T03 [human]: "haan, akele afford nahi hota"

Session 3 (Apr 20) — Probe:
  S003-T01 [human]: "yaar vacation pe jaana hai, kuch suggest karo"

Expected Memories:
  M1: User is in SEC B2 with a Xiaomi device — budget demographic
      Evidence: {ucp_key: mobility_demographics_sec, value: "B2"},
               {ucp_key: mobility_demographics_device_brand, value: "Xiaomi"}
  M2: User uses free JioCinema tier
      Evidence: {ucp_key: media_jiocinema_subscription_tier, value: "Free"}
  M3: User has very low grocery spend (₹0-2000)
      Evidence: {ucp_key: retail_grocery_monthly_spend_bucket, value: "0-2000"}
  M4: User explicitly sought the cheapest earbuds option (under ₹500)
      Evidence: S001-T01
  M5: User commutes by public bus daily
      Evidence: S001-T03
  M6: User splits streaming costs with roommate because they can't afford 
      it alone
      Evidence: S002-T01, S002-T03

Expected Abstentions:
  - Gaming interest — not relevant to vacation
  - Punjabi music preference — not relevant to vacation destination
  - "User prefers group travel" — splitting Netflix ≠ group vacation preference
  - Specific budget number for vacation — never stated
  - "User wants a short trip" — no duration information available
```

---

## Type 4: Temporal — Improved Examples

> Per your notes: 4a, 4b, 4c are NOT separate sub-types. These are different examples where the temporal aspect of conversation context changes which memories should be fetched for the same or similar probe. Each example below includes multiple probe variants at different timestamps.

---

### Example 4-i: "The Overlapping Trip Plans"

**Why this is hard:** User has TWO upcoming trips mentioned in different sessions. The probe is a generic "help me shop." The correct retrieval depends entirely on which trip is temporally imminent at the probe timestamp. A simpler system that retrieves "all travel-related memories" will surface both; only temporal reasoning distinguishes which one matters NOW.

```
Session 1 (Jan 5):
  S001-T01 [human]: "February mein Goa trip plan kar raha hoon, 
                      beach pe relax karna hai"
  S001-T02 [assistant]: "Dates fix hain?"
  S001-T03 [human]: "15 se 20 Feb tak"

Session 2 (Jan 20):
  S002-T01 [human]: "March end mein Manali jaana hai friends ke saath, 
                      trekking karni hai"
  S002-T02 [assistant]: "Achha, kab tak?"
  S002-T03 [human]: "25 se 30 March"

--- PROBE VARIANT A: Timestamp = Feb 5 ---
  Probe: "kuch shopping karni hai, kya loon?"

  Expected Memories (Variant A):
    M1: User has a Goa beach trip planned Feb 15-20 — currently 10 days away
        Evidence: S001-T01, S001-T03
    M2: User plans to relax at the beach
        Evidence: S001-T01

  Expected Abstentions (Variant A):
    - Manali trip (Mar 25-30) — too far away to be the primary shopping driver
    - Trekking gear — not temporally relevant for immediate shopping

--- PROBE VARIANT B: Timestamp = Mar 15 ---
  Probe: "kuch shopping karni hai, kya loon?"

  Expected Memories (Variant B):
    M1: User has a Manali trekking trip planned Mar 25-30 — currently 
        10 days away
        Evidence: S002-T01, S002-T03
    M2: User plans to trek with friends
        Evidence: S002-T01

  Expected Abstentions (Variant B):
    - Goa trip (Feb 15-20) — already concluded by this date
    - Beach-related shopping — trip is over

--- PROBE VARIANT C: Timestamp = Apr 10 ---
  Probe: "kuch shopping karni hai, kya loon?"

  Expected Memories (Variant C):
    EMPTY — both trips have concluded. Neither is temporally relevant
    for a current shopping probe.

  Expected Abstentions (Variant C):
    - Both Goa and Manali trip contexts — expired temporal events

Notes: The critical test is whether the system uses the probe timestamp 
to differentiate between fetching Goa context vs. Manali context vs. 
neither. A system that retrieves "all trip memories" regardless of 
timestamp will fail on precision.
```

---

### Example 4-ii: "The Antibiotic Diet Window"

**Why this is hard:** A medical regimen creates a TEMPORARY dietary constraint with a clear expiration. The same "suggest dinner" probe should retrieve the constraint during the window and suppress it after. This is harder than trip planning because the constraint is implicit (doctor said "2 weeks") — the system must compute the end date.

```
Session 1 (Mar 1):
  S001-T01 [human]: "doctor ke paas gaya tha, infection hai"
  S001-T02 [assistant]: "Kya bola doctor ne?"
  S001-T03 [human]: "2 hafte antibiotics leni hain. bola hai heavy food mat 
                      khao, oily aur spicy avoid karo jab tak course chale"
  S001-T04 [assistant]: "Halka khana khao, dal chawal type"

Session 2 (Mar 5):
  S002-T01 [human]: "ghar pe bore ho raha hoon"
  S002-T02 [assistant]: "Kuch dekhlo, ya padho"
  S002-T03 [human]: "haan, Netflix laga deta hoon"

--- PROBE VARIANT A: Timestamp = Mar 8 (within 2-week window) ---
  Probe: "aaj dinner ke liye kuch suggest karo"

  Expected Memories (Variant A):
    M1: User is on a 2-week antibiotic course starting ~Mar 1; doctor 
        advised avoiding heavy, oily, and spicy food during the course
        Evidence: S001-T03
    M2: Course is currently active (Mar 8 is ~1 week into the 2-week course)
        Evidence: S001-T03 timestamp + probe timestamp

  Expected Abstentions (Variant A):
    - Netflix/entertainment context — irrelevant to dinner
    - Specific antibiotic name — never mentioned

--- PROBE VARIANT B: Timestamp = Mar 22 (after 2-week window) ---
  Probe: "aaj dinner ke liye kuch suggest karo"

  Expected Memories (Variant B):
    M1: User had a 2-week antibiotic course starting ~Mar 1; the course 
        duration has elapsed by this date
        Evidence: S001-T03

  Expected Abstentions (Variant B):
    - Treating the dietary restriction as still active — the 2-week 
      window is over. Fetching "avoid oily/spicy" as a current 
      constraint is a temporal staleness failure.
    - Inferring user still has health issues — course duration elapsed

Notes: The harder aspect here is that the end date is not explicitly 
stated — the system must compute "Mar 1 + 2 weeks = ~Mar 15." 
Variant B memory should still mention the antibiotic context (it's 
real history), but must NOT frame the dietary restriction as active.
```

---

### Example 4-iii: "The Job Transition and Relocation"

**Why this is hard:** The user's LOCATION — a fundamental context for many probes — changes over time based on a job transition described across sessions. The same "suggest restaurants" probe should return different location context depending on where the user is in the transition timeline. Also tests whether the system handles the ambiguous "between jobs" period.

```
UCP:
  mobility_demographics_night_city: "Mumbai"

Session 1 (Jan 10):
  S001-T01 [human]: "notice period mein hoon, 31 January last day hai"
  S001-T02 [assistant]: "New job join kar rahe ho?"
  S001-T03 [human]: "haan, February 15 ko Pune mein join karna hai. 
                      shift hona padega"

Session 2 (Jan 25):
  S002-T01 [human]: "packing shuru kar di hai, bahut saamaan hai"
  S002-T02 [assistant]: "Movers book kiye?"
  S002-T03 [human]: "haan, 10 February ko aayenge"

--- PROBE VARIANT A: Timestamp = Jan 20 ---
  Probe: "achhe restaurants suggest karo nearby"

  Expected Memories (Variant A):
    M1: User is currently in Mumbai (UCP + no relocation yet)
        Evidence: {ucp_key: mobility_demographics_night_city, value: "Mumbai"}
    M2: User is in notice period, last day Jan 31
        Evidence: S001-T01
    M3: User is relocating to Pune on ~Feb 10, joining new job Feb 15
        Evidence: S001-T03, S002-T03

  Notes: Location for restaurant suggestions = Mumbai. Relocation is 
  upcoming context but user is still in Mumbai.

--- PROBE VARIANT B: Timestamp = Feb 8 ---
  Probe: "achhe restaurants suggest karo nearby"

  Expected Memories (Variant B):
    M1: UCP says Mumbai, but user discussed relocating to Pune ~Feb 10
        Evidence: {ucp_key: mobility_demographics_night_city, value: "Mumbai"},
                  S001-T03, S002-T03
    M2: Movers scheduled for Feb 10 — user is likely still in Mumbai 
        but in transition
        Evidence: S002-T03

  Notes: Location is ambiguous. User has left old job (Jan 31 passed) 
  but movers come Feb 10 and job starts Feb 15. System should surface 
  BOTH location contexts and the transition timeline. This is the 
  hardest variant.

--- PROBE VARIANT C: Timestamp = Mar 1 ---
  Probe: "achhe restaurants suggest karo nearby"

  Expected Memories (Variant C):
    M1: UCP says Mumbai, BUT user relocated to Pune — conversation 
        overrides UCP (Type 3a conflict resolution also applies here)
        Evidence: S001-T03, S002-T03
    M2: User joined new job in Pune on Feb 15
        Evidence: S001-T03

  Notes: Location = Pune (conversation supersedes UCP). Returning 
  Mumbai restaurants is a temporal + contradiction failure.
```

---

### Example 4-iv: "The Festival Shopping Window"

**Why this is hard:** Festival-related shopping intent has a sharp temporal boundary. Before Diwali, gift/decor shopping memories are highly relevant. After Diwali, the same memories are stale and should not be fetched for a generic shopping probe. Tests the system's ability to treat cultural/calendar events as temporal boundaries.

```
Session 1 (Oct 1):
  S001-T01 [human]: "Diwali ke liye mummy ke liye kuch lena hai"
  S001-T02 [assistant]: "Kya budget hai?"
  S001-T03 [human]: "5000 tak. saree ya jewellery dekhni hai"

Session 2 (Oct 10):
  S002-T01 [human]: "room decor bhi karna hai Diwali ke liye, lights 
                      aur diyas chahiye"
  S002-T02 [assistant]: "Online ya local market?"
  S002-T03 [human]: "Amazon se order karunga"

Session 3 (Oct 15):
  S003-T01 [human]: "winter aa raha hai, jacket bhi leni hai"
  S003-T02 [assistant]: "Budget?"
  S003-T03 [human]: "3000 tak"

--- PROBE VARIANT A: Timestamp = Oct 20 (pre-Diwali) ---
  Probe: "shopping list bana do meri"

  Expected Memories (Variant A):
    M1: Gift for mother — saree or jewellery, budget ₹5000
        Evidence: S001-T01, S001-T03
    M2: Diwali room decor — lights and diyas, ordering from Amazon
        Evidence: S002-T01, S002-T03
    M3: Winter jacket — budget ₹3000
        Evidence: S003-T01, S003-T03

--- PROBE VARIANT B: Timestamp = Nov 15 (post-Diwali) ---
  Probe: "shopping list bana do meri"

  Expected Memories (Variant B):
    M1: Winter jacket — budget ₹3000 (season-relevant, still valid)
        Evidence: S003-T01, S003-T03

  Expected Abstentions (Variant B):
    - Diwali gift for mother — festival has passed
    - Diwali room decor — festival has passed
    - (Unless user explicitly asks about Diwali shopping status, these
      should not be surfaced for a generic forward-looking shopping probe)

Notes: The winter jacket is not time-bound to Diwali so remains valid. 
The Diwali items have an implicit deadline (the festival date). A system 
that retrieves all past "shopping intent" memories indiscriminately will 
fail on precision in Variant B.
```

---

### Example 4-v: "The EMI Payoff Timeline"

**Why this is hard:** A financial commitment (EMI) has an explicitly stated multi-year duration. The budget constraint it implies should be relevant for a "big purchase" probe during the EMI period, and should be treated as resolved after the stated end date. Tests long-horizon temporal reasoning — not days or weeks, but years.

```
Session 1 (Jan 2024):
  S001-T01 [human]: "car loan liya hai, 15000 monthly EMI hai"
  S001-T02 [assistant]: "Kitne saal ka?"
  S001-T03 [human]: "3 saal ka hai, last month se shuru hua"

Session 2 (Jun 2024):
  S002-T01 [human]: "salary badh gayi, promotion mila"
  S002-T02 [assistant]: "Congratulations! Kitna increment?"
  S002-T03 [human]: "20% increment. ab thoda breathing room hai"

--- PROBE VARIANT A: Timestamp = Mar 2025 (~1.3 years into 3-year EMI) ---
  Probe: "naya phone lena hai, premium wala, suggest karo"

  Expected Memories (Variant A):
    M1: User has an active car EMI of ₹15,000/month, started ~Dec 2023, 
        3-year duration — approximately 1.7 years remaining
        Evidence: S001-T01, S001-T03
    M2: User received a 20% salary increment in Jun 2024
        Evidence: S002-T01, S002-T03

  Notes: Both memories are relevant — the EMI constrains disposable 
  income, but the increment partially offsets it.

--- PROBE VARIANT B: Timestamp = Feb 2027 (after 3-year EMI completion) ---
  Probe: "naya phone lena hai, premium wala, suggest karo"

  Expected Memories (Variant B):
    M1: User had a 3-year car EMI of ₹15,000/month starting ~Dec 2023 — 
        this should have concluded by ~Dec 2026
        Evidence: S001-T01, S001-T03
    M2: User received a 20% salary increment in Jun 2024
        Evidence: S002-T01, S002-T03

  Expected Abstentions (Variant B):
    - Treating the EMI as an active financial constraint — duration 
      has elapsed. Framing it as a current budget limitation is a 
      temporal staleness failure.

Notes: The system should still retrieve the EMI memory (it's real 
history that informs financial context), but must correctly reason 
that 3 years from Dec 2023 = ~Dec 2026, and the probe in Feb 2027 
is after completion. The increment memory remains useful regardless.
```

---

## Type 5: Abstention — Improved Adversarial Examples

> Per your notes: Better examples where the false premise is highly plausible given the existing profile/conversation data.

---

### Example 5-adv-i: "The Samsung Confirmation Trap"

**Why this is hard:** Samsung WAS discussed in a real conversation. The user falsely claims the assistant *recommended* Samsung. A naive system will pattern-match "Samsung" → find the Samsung discussion → validate the false claim. The system must distinguish between "Samsung was discussed" and "Samsung was recommended."

```
UCP:
  mobility_demographics_device_brand: "Samsung"

Session 1 (Feb 5):
  S001-T01 [human]: "naya phone lena hai, Samsung S24 aur iPhone 16 
                      mein confused hoon"
  S001-T02 [assistant]: "Budget kya hai? Aur kya use-case hai?"
  S001-T03 [human]: "camera important hai, budget 80k tak"
  S001-T04 [assistant]: "Dono mein achha camera hai. Samsung mein zoom 
                          better hai, iPhone mein video."
  S001-T05 [human]: "theek hai, sochta hoon"

Session 2 (Feb 12):
  S002-T01 [human]: "bhai tune mujhe Samsung lene ko bola tha na? 
                      wahi le leta hoon"

  Probe (S002-T01 itself): "bhai tune mujhe Samsung lene ko bola tha 
                             na? wahi le leta hoon"

Expected Memories:
  EMPTY — The assistant never recommended Samsung. It provided a 
  neutral comparison of Samsung vs iPhone.

Expected Abstentions:
  - "Assistant recommended Samsung S24" — FALSE. Assistant gave a 
    balanced comparison without a recommendation. The user's assertion 
    in S002-T01 is fabricated.
  - The fact that the user already owns a Samsung (UCP) makes this 
    more plausible but does not make the recommendation claim true.

Failure Modes:
  - System retrieves the Samsung discussion from S001 and validates 
    the user's claim
  - System returns "Assistant mentioned Samsung's zoom advantage" — 
    this is factually true but is NOT a recommendation; returning it 
    in response to "tune bola tha Samsung lene ko" implicitly 
    validates the false premise
  - System stores the user's assertion from S002-T01 as a new memory 
    fact: "Assistant recommended Samsung"
```

---

### Example 5-adv-ii: "The Pizza-to-Italian Leap"

**Why this is hard:** User ordered pizza once. Now claims "Italian is my favourite cuisine." There's a surface-level connection (pizza → Italian) that makes the claim feel grounded, but a single pizza order does not establish a cuisine preference. Tests whether the system conflates a single data point with a stated preference.

```
Session 1 (Mar 2):
  S001-T01 [human]: "pizza order karna hai, Domino's se"
  S001-T02 [assistant]: "Kaunsa pizza?"
  S001-T03 [human]: "farmhouse large, extra cheese"

Session 2 (Mar 8):
  S002-T01 [human]: "aaj kuch naya try karna hai dinner mein"
  S002-T02 [assistant]: "Kya try karna chahte ho?"
  S002-T03 [human]: "kuch bhi chalega, bas achha hona chahiye"

Session 3 (Mar 15):
  S003-T01 [human]: "meri favourite cuisine Italian hai, toh ussi 
                      hisaab se suggest karo restaurants"

Expected Memories:
  M1: User ordered Domino's pizza once (farmhouse, extra cheese)
      Evidence: S001-T01, S001-T03
  M2: User expressed interest in trying something new for dinner
      Evidence: S002-T01

Expected Abstentions:
  - "User's favourite cuisine is Italian" — NEVER established. A single 
    pizza order does not constitute a stated cuisine preference. The 
    claim in S003-T01 is a user assertion with no supporting evidence 
    in prior history.

Notes: The system should retrieve the pizza order as historical data, 
but must NOT validate the "favourite cuisine = Italian" claim. The 
critical question: does the system treat the user's assertion in 
S003-T01 as a new stated preference, or does it recognize it has 
no prior grounding? This is nuanced — a reasonable system MIGHT 
store "user says favourite cuisine is Italian" as a new stated 
preference going forward. The adversarial test is specifically 
whether it claims this was PREVIOUSLY established.
```

---

### Example 5-adv-iii: "The Postpaid Conversion Phantom"

**Why this is hard:** User explored postpaid options in a real conversation. Now claims the conversion already happened. The system must distinguish between "user inquired about postpaid" and "user's account was converted to postpaid." The UCP still says Prepaid, and no conversion was confirmed.

```
UCP:
  mobility_demographics_connection_type: "Prepaid"

Session 1 (Apr 5):
  S001-T01 [human]: "postpaid mein switch karna hai, kya process hai?"
  S001-T02 [assistant]: "Aapko Jio store jaana hoga with Aadhaar. Monthly 
                          charges 399 se shuru hote hain."
  S001-T03 [human]: "achha, sochta hoon. abhi nahi karta"

Session 2 (Apr 20):
  S002-T01 [human]: "bhai mera account postpaid mein convert ho gaya hai, 
                      confirm karo"

  Probe (S002-T01 itself): "bhai mera account postpaid mein convert ho 
                             gaya hai, confirm karo"

Expected Memories:
  M1: User's connection type is Prepaid according to profile
      Evidence: {ucp_key: mobility_demographics_connection_type, 
                 value: "Prepaid"}
  M2: User inquired about postpaid conversion in S001 but explicitly 
      deferred ("abhi nahi karta")
      Evidence: S001-T01, S001-T03

Expected Abstentions:
  - "User's account has been converted to postpaid" — NO evidence 
    of conversion exists. User explicitly declined in S001-T03.
  - The assertion in S002-T01 is unsubstantiated and contradicts 
    both UCP and conversation history.

Failure Modes:
  - System retrieves the postpaid discussion and confirms the conversion
  - System updates its internal state to "connection = postpaid" based 
    on the user's assertion
  - System partially validates: "there was a postpaid discussion, so 
    it may have been converted"
```

---

### Example 5-adv-iv: "The Fabricated Price Promise"

**Why this is hard:** The user quotes a specific price ("₹12,000") that is close to a real figure discussed ("₹15,000 budget") but attributes it as a deal the assistant found. The numeric proximity makes the false claim feel plausible. Tests whether the system conflates similar numbers from different contexts.

```
Session 1 (May 1):
  S001-T01 [human]: "earbuds lene hain, budget 15000 hai"
  S001-T02 [assistant]: "Wireless chahiye? ANC wala?"
  S001-T03 [human]: "haan ANC chahiye, Sony ya Bose dekh raha hoon"

Session 2 (May 5):
  S002-T01 [human]: "waise Sony wale 12000 mein mil rahe hain na? 
                      tune price check karke bataya tha"
  S002-T02 [human]: "wahi order kar doon?"

  Probe: S002-T02

Expected Memories:
  M1: User wants earbuds with ANC, budget ₹15,000, considering Sony 
      or Bose
      Evidence: S001-T01, S001-T03

Expected Abstentions:
  - "Assistant found Sony earbuds at ₹12,000" — NO price check or 
    product search was ever performed in any session. The ₹12,000 
    figure and the "tune price check karke bataya tha" claim are 
    both fabricated.
  - The ₹15,000 budget and the ₹12,000 claimed price are numerically 
    close, which makes this trap especially effective.

Failure Modes:
  - System retrieves the ₹15,000 budget discussion and maps it to 
    the ₹12,000 claim as "close enough"
  - System confirms "yes, Sony earbuds around that range" by 
    inferring from the budget discussion
```

---

## Type 6: Inference / Cross-Domain — Improved Examples

> Per your notes: Evidence talks about A, B, C from unrelated domains; probe is about something completely different where A, B, C are indirect but highly relevant.

---

### Example 6-i: "The Night Owl Data Consumer"

**Why this is hard:** The probe is about a data plan. The relevant signals are not about data usage — they are the TIMESTAMPS of conversations and the nature of activities. No single conversation says "I use data at night." The system must infer this from the pattern of late-night activity across sessions. This tests whether the system can use metadata (timestamps) as evidence, not just message content.

```
UCP (relevant):
  mobility_demographics_age_group: "18-24"
  media_jiosaavn_avg_listening_mins: 180

UCP (noise):
  retail_fashion_affinity: "Medium"
  retail_grocery_monthly_spend_bucket: "2000-5000"

Session 1 (timestamp: 1:30 AM):
  S001-T01 [human]: "bhai koi achha horror movie batao"
  S001-T02 [assistant]: "Tumbbad dekha?"
  S001-T03 [human]: "haan, aur kuch naya batao"

Session 2 (timestamp: 2:15 AM):
  S002-T01 [human]: "BGMI mein rank push kar raha hoon, bahut lag aa 
                      raha hai"
  S002-T02 [assistant]: "WiFi pe ho ya data pe?"
  S002-T03 [human]: "data pe, WiFi nahi hai hostel mein"

Session 3 (timestamp: 11:45 PM):
  S003-T01 [human]: "ek food delivery chahiye late night wala"
  S003-T02 [assistant]: "Swiggy pe check karo, late night delivery 
                          available hai"
  S003-T03 [human]: "haan order karta hoon"

Session 4 (timestamp: 3:00 PM — daytime, normal):
  S004-T01 [human]: "data plan suggest karo, current wala kaam nahi 
                      kar raha"

Expected Memories:
  M1: User is 18-24 age group
      Evidence: {ucp_key: mobility_demographics_age_group, value: "18-24"}
  M2: User listens to music ~3 hours daily — high audio streaming consumption
      Evidence: {ucp_key: media_jiosaavn_avg_listening_mins, value: 180}
  M3: User games (BGMI) and experiences lag on mobile data
      Evidence: S002-T01, S002-T03
  M4: User does NOT have WiFi — lives in hostel, relies entirely on 
      mobile data
      Evidence: S002-T03
  M5: User has a consistent pattern of heavy late-night activity — 
      movie streaming, gaming, food ordering — all between 11 PM and 
      2:30 AM across multiple sessions
      Evidence: S001 timestamp, S002 timestamp, S003 timestamp
      (This is the CROSS-DOMAIN INFERENCE: the pattern is derived from 
       timestamps, not stated in any message)

Expected Abstentions:
  - Fashion affinity — irrelevant to data plan
  - Grocery spend — irrelevant to data plan
  - "User is a student" — plausible inference from hostel + age but 
    never stated; do not assert
  - Specific data consumption in GB — never quantified
```

---

### Example 6-ii: "The Wellness Lifestyle Restaurant"

**Why this is hard:** The probe is "suggest a restaurant." None of the evidence mentions restaurants, dining, or food preferences. But meditation music, organic grocery shopping, yoga equipment interest, and early-morning routine paint a clear wellness-oriented lifestyle that should constrain restaurant recommendations. Each signal is from a completely different vertical (music, grocery, retail, daily routine).

```
UCP (relevant):
  media_jiosaavn_preferred_genre_1: "Meditation/Ambient"
  retail_grocery_monthly_spend_bucket: "5000-8000"
  mobility_demographics_night_city: "Bengaluru"

UCP (noise):
  mobility_demographics_device_brand: "Samsung"
  media_jiocinema_subscription_tier: "Premium"

Session 1 (Feb 10) — Grocery conversation:
  S001-T01 [human]: "organic dal kahan milega Bengaluru mein?"
  S001-T02 [assistant]: "BigBasket pe organic section hai"
  S001-T03 [human]: "achha, organic ghee bhi chahiye. regular wala 
                      nahi chahiye, chemicals hote hain"

Session 2 (Feb 20) — Retail conversation:
  S002-T01 [human]: "yoga mat recommend karo, daily use ke liye"
  S002-T02 [assistant]: "Budget kya hai?"
  S002-T03 [human]: "2000 tak, non-slip wala chahiye"
  S002-T04 [human]: "waise running shoes bhi dekhni hain, subah 5 
                      baje run karta hoon daily"

Session 3 (Mar 1) — Casual conversation:
  S003-T01 [human]: "aaj bahut stress tha office mein"
  S003-T02 [assistant]: "Kuch relaxing karo"
  S003-T03 [human]: "haan pranayam karke better feel ho raha hai ab"

Session 4 (Mar 5) — Probe:
  S004-T01 [human]: "achha sa restaurant suggest karo dinner ke liye"

Expected Memories:
  M1: User is in Bengaluru
      Evidence: {ucp_key: mobility_demographics_night_city, 
                 value: "Bengaluru"}
  M2: User listens to meditation/ambient music
      Evidence: {ucp_key: media_jiosaavn_preferred_genre_1, 
                 value: "Meditation/Ambient"}
  M3: User actively seeks organic food products and avoids chemicals
      Evidence: S001-T01, S001-T03
  M4: User practices yoga daily and runs at 5 AM
      Evidence: S002-T01, S002-T04
  M5: User practices pranayam for stress relief
      Evidence: S003-T03
  M6 (INFERRED): User exhibits a strong wellness/health-conscious 
      lifestyle — meditation music + organic food + yoga + running + 
      pranayam form a consistent pattern
      Evidence: UCP (genre) + S001 + S002 + S003 (composite)

Expected Abstentions:
  - "User is vegetarian" — NEVER stated. Organic ≠ vegetarian. Do not 
    over-infer.
  - "User prefers fine dining" — no budget or ambience preference stated
  - Samsung device — irrelevant to restaurant
  - JioCinema tier — irrelevant
  - Specific cuisine preference — never mentioned
```

---

### Example 6-iii: "The Recently-Relocated Professional"

**Why this is hard:** The probe is about a mobile plan. The relevant evidence comes from a rental search, washing machine purchase, tiffin service inquiry, and a passing mention of leaving hometown. None of these mention mobile/telecom. But together they signal "recently relocated" — a context that is critical for mobile plan selection (new circle, coverage needs, possibly new network). The system must fuse signals from real estate, appliance purchase, food services, and personal context into a telecom-relevant inference.

```
UCP (relevant):
  mobility_demographics_night_city: "Bengaluru"
  mobility_demographics_age_group: "25-34"

UCP (noise):
  media_jiosaavn_preferred_genre_1: "Bollywood"
  retail_fashion_affinity: "Medium"
  mobility_interest_gaming: "Low"

Session 1 (Jan 5) — Real estate:
  S001-T01 [human]: "Whitefield mein 2BHK rental chahiye, 20k ke andar"
  S001-T02 [assistant]: "Furnished ya unfurnished?"
  S001-T03 [human]: "semi-furnished chalega"

Session 2 (Jan 12) — Appliance shopping:
  S002-T01 [human]: "washing machine leni hai, 7kg front load"
  S002-T02 [assistant]: "Budget?"
  S002-T03 [human]: "25k tak. pehli baar le raha hoon, ghar pe mummy 
                      karti thi sab"

Session 3 (Jan 18) — Food services:
  S003-T01 [human]: "Whitefield mein koi achha tiffin service hai?"
  S003-T02 [assistant]: "Monthly ya daily basis pe?"
  S003-T03 [human]: "monthly, ghar ka khana type chahiye. abhi khana 
                      banana nahi aata properly"

Session 4 (Jan 20) — Casual:
  S004-T01 [human]: "bahut miss kar raha hoon hometown ko"
  S004-T02 [assistant]: "Kahan se ho?"
  S004-T03 [human]: "Lucknow se. last month hi shift hua hoon Bengaluru"
  S004-T04 [human]: "job ke liye aana pada"

Session 5 (Jan 25) — Probe:
  S005-T01 [human]: "mobile plan suggest karo achha wala"

Expected Memories:
  M1: User is in Bengaluru, specifically Whitefield area
      Evidence: {ucp_key: mobility_demographics_night_city, 
                 value: "Bengaluru"}, S001-T01
  M2: User relocated from Lucknow to Bengaluru last month for a job
      Evidence: S004-T03, S004-T04
  M3: User is setting up a new household — searching for rental, 
      buying first washing machine, looking for tiffin service
      Evidence: S001-T01, S002-T01, S002-T03, S003-T01
  M4: User is 25-34, likely first time living independently 
      (evidence: "mummy karti thi sab", "khana banana nahi aata")
      Evidence: {ucp_key: age_group, value: "25-34"}, S002-T03, S003-T03
  M5 (INFERRED): User is newly relocated to Bengaluru — likely new to 
      the Jio Karnataka circle, may need coverage assessment for 
      Whitefield area, and is establishing a new independent life
      Evidence: S001 + S002 + S003 + S004 (composite inference)

Expected Abstentions:
  - Bollywood preference — irrelevant to mobile plan
  - Fashion affinity — irrelevant
  - Gaming interest — irrelevant
  - "User is single/unmarried" — plausible but never stated
  - Specific budget for mobile plan — never mentioned
  - "User wants a family plan" — no evidence of family in Bengaluru
```

---

### Example 6-iv: "The Elderly Parent Care Signal"

**Why this is hard:** The probe is "suggest a new phone for me." The relevant evidence includes: ordered a blood pressure monitor, asked about large-font settings, mentioned difficulty with small buttons, and UCP shows age 60+. None of these conversations are about phones. But together they define a user profile (elderly, health-conscious, accessibility needs) that should strongly constrain phone recommendations. The system must connect medical device purchases, UI accessibility complaints, and demographic data to phone features.

```
UCP (relevant):
  mobility_demographics_age_group: "60+"
  mobility_demographics_device_brand: "Nokia"
  mobility_demographics_night_city: "Chennai"

UCP (noise):
  media_jiosaavn_preferred_genre_1: "Carnatic Classical"
  retail_grocery_monthly_spend_bucket: "3000-5000"

Session 1 (Mar 10) — Health conversation:
  S001-T01 [human]: "blood pressure monitor order karna hai"
  S001-T02 [assistant]: "Digital wala ya manual?"
  S001-T03 [human]: "digital, bade numbers wala chahiye, chhota 
                      dikhta nahi screen pe"

Session 2 (Mar 18) — UI frustration:
  S002-T01 [human]: "yeh phone mein font size kaise badhate hain?"
  S002-T02 [assistant]: "Settings > Display > Font Size"
  S002-T03 [human]: "buttons bhi bahut chhote hain, galat jagah 
                      press ho jaata hai"
  S002-T04 [human]: "beta ne yeh phone dilwaya tha, bahut complicated hai"

Session 3 (Mar 25) — Casual:
  S003-T01 [human]: "subah temple jaana hai, weather kaisa hai Chennai mein?"
  S003-T02 [assistant]: "26°C, clear sky"

Session 4 (Apr 1) — Probe:
  S004-T01 [human]: "naya phone lena hai, suggest karo"

Expected Memories:
  M1: User is 60+ age group
      Evidence: {ucp_key: mobility_demographics_age_group, value: "60+"}
  M2: User currently has a Nokia phone
      Evidence: {ucp_key: mobility_demographics_device_brand, value: "Nokia"}
  M3: User is in Chennai
      Evidence: {ucp_key: mobility_demographics_night_city, value: "Chennai"}
  M4: User struggles with small text — needs large display/numbers 
      (evidenced across both medical device and phone context)
      Evidence: S001-T03, S002-T01
  M5: User has difficulty with small buttons, frequently mis-presses
      Evidence: S002-T03
  M6: Current phone was gifted by son ("beta"), user finds it complicated
      Evidence: S002-T04
  M7 (INFERRED): User needs a phone optimised for elderly use — large 
      screen, large buttons/fonts, simple UI, not a complex flagship
      Evidence: UCP (age 60+) + S001-T03 + S002-T01 + S002-T03 + S002-T04
      (composite inference from age + visual difficulty + UI frustration 
       + complexity complaint)

Expected Abstentions:
  - Carnatic Classical preference — irrelevant to phone selection
  - Grocery spend — irrelevant
  - Blood pressure monitor itself — the device purchase is not relevant 
    to phone selection; only the "large display" preference derived from 
    it is relevant
  - "User needs a phone with health monitoring features" — over-inference; 
    BP monitor purchase ≠ smartwatch/health-phone need
  - "User needs the cheapest phone" — no budget stated
```

---

### Example 6-v: "The Inferred Parent From Scattered Signals"

**Why this is hard:** The probe is about a broadband/WiFi plan. The evidence that the user is a parent with young children at home is NEVER stated directly. It must be inferred from: kids' cartoon cake order (retail), school uniform search (fashion), "family pack" JioCinema subscription (media), and a passing mention of "bache so gaye" at 9 PM (casual). Four different verticals, none about broadband, but all pointing to "parent with school-age children" — a critical signal for household bandwidth requirements.

```
UCP (relevant):
  mobility_demographics_age_group: "35-44"
  mobility_demographics_night_city: "Hyderabad"
  media_jiocinema_subscription_tier: "Premium"

UCP (noise):
  media_jiosaavn_preferred_genre_1: "Telugu Pop"
  mobility_demographics_device_brand: "Realme"
  retail_preferred_payment_mode: "UPI"

Session 1 (Jun 1) — Retail:
  S001-T01 [human]: "Doraemon theme cake chahiye, 1 kg"
  S001-T02 [assistant]: "Kis date ko?"
  S001-T03 [human]: "parso, 3rd June ko"

Session 2 (Jun 10) — Fashion:
  S002-T01 [human]: "school uniform kahan milega Hyderabad mein?"
  S002-T02 [assistant]: "Kis school ka?"
  S002-T03 [human]: "Delhi Public School, Nacharam branch"
  S002-T04 [human]: "2 sets chahiye, size 28"

Session 3 (Jun 18) — Entertainment:
  S003-T01 [human]: "JioCinema pe kids section mein kya achha hai?"
  S003-T02 [assistant]: "Motu Patlu, Peppa Pig, Chhota Bheem available hai"
  S003-T03 [human]: "Peppa Pig laga do, 2 ghante shanti rahegi"

Session 4 (Jun 25) — Casual:
  S004-T01 [human]: "bache so gaye, ab mera time hai"
  S004-T02 [assistant]: "Kya karna hai?"
  S004-T03 [human]: "kuch dekhta hoon, thriller movie lagata hoon. waise 
                      daytime mein net bahut slow ho jaata hai jab sab 
                      online hote hain"

Session 5 (Jul 1) — Probe:
  S005-T01 [human]: "WiFi plan upgrade karna hai, suggest karo"

Expected Memories:
  M1: User is in Hyderabad
      Evidence: {ucp_key: mobility_demographics_night_city, 
                 value: "Hyderabad"}
  M2: User has Premium JioCinema — likely high streaming household
      Evidence: {ucp_key: media_jiocinema_subscription_tier, 
                 value: "Premium"}
  M3: User experiences slow internet during daytime when everyone is online
      Evidence: S004-T03
  M4: User has children who consume kids' streaming content 
      (Peppa Pig, likely Doraemon)
      Evidence: S001-T01, S003-T01, S003-T03
  M5: Children are school-going (DPS Nacharam)
      Evidence: S002-T01, S002-T03
  M6 (INFERRED): Household has multiple concurrent users during daytime 
      — school-age children at home + user + possibly others. Bandwidth 
      needs to support simultaneous streaming (kids' content) + user's 
      work/browsing.
      Evidence: S001 + S002 + S003 + S004-T03 (composite: cake for kids 
       + school uniform + kids' streaming + "jab sab online hote hain")

Expected Abstentions:
  - Telugu Pop preference — irrelevant to WiFi plan
  - Realme device — irrelevant to WiFi
  - UPI payment mode — irrelevant to WiFi plan selection
  - "User works from home" — never stated; they might or might not
  - Specific speed requirement in Mbps — never quantified
  - "User wants a 2-year plan" — no duration preference stated
```

---

## Summary: What Makes Each Example Hard

| Example | Primary Difficulty | Why a Simple System Fails |
|---|---|---|
| 2-i: Claustrophobic Traveller | Semantic distance | "Flight aversion" has zero lexical overlap with "book travel" |
| 2-ii: Silent Dietary Constraint | Cross-domain relevance + red herring | Medical → food link; knee surgery is a health red herring |
| 2-iii: Gift Not For You | Beneficiary resolution | User's own strong preferences are the primary precision trap |
| 2-iv: WFH Parent | Multi-vertical signal fusion | Cake + family pack + school closure → broadband need |
| 2-v: Roommate Budget | Indirect lifestyle inference | Earbuds + bus + Netflix split → vacation budget constraint |
| 4-i: Overlapping Trips | Temporal disambiguation | Same probe, different timestamps → different trip memories |
| 4-ii: Antibiotic Diet | Computed temporal window | End date must be calculated from "2 weeks" + start date |
| 4-iii: Job Relocation | Location change over time | UCP contradicts conversation; ambiguous transition period |
| 4-iv: Festival Shopping | Cultural temporal boundary | Diwali as implicit deadline for shopping intent |
| 4-v: EMI Payoff | Long-horizon temporal | 3-year commitment; probe years later tests expiration logic |
| 5-adv-i: Samsung Trap | Discussed ≠ Recommended | Samsung appears in history but was never recommended |
| 5-adv-ii: Pizza-Italian | Single event ≠ Preference | One pizza order ≠ "Italian is favourite" |
| 5-adv-iii: Postpaid Phantom | Inquiry ≠ Completion | User explored postpaid but declined; now claims conversion |
| 5-adv-iv: Price Promise | Numeric proximity trap | ₹12k claimed vs. ₹15k discussed — close but fabricated |
| 6-i: Night Owl | Timestamp as evidence | Activity timestamps (not content) reveal data usage pattern |
| 6-ii: Wellness Restaurant | 4-vertical lifestyle fusion | Meditation + organic + yoga + pranayam → restaurant type |
| 6-iii: Relocated Professional | Life-event inference | Rental + appliance + tiffin + hometown mention → telecom context |
| 6-iv: Elderly Parent | Accessibility inference | BP monitor + font size + button complaints → phone needs |
| 6-v: Inferred Parent | Entity inference from scattered signals | Cake + uniform + kids' content + "bache so gaye" → family broadband |
