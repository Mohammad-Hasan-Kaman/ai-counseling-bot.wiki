# Architecture

How the pieces fit together: a messenger platform, a conversation state machine, a local AI
engine, and three SQLite files — plus one JSON dataset that the engine indexes at startup.

---

## The layered view

```
┌──────────────────────────────────────────────────────────────────────┐
│ LAYER 1 — PLATFORM                                                   │
│ Bale messenger  ⇄  https://tapi.bale.ai/bot  (python-telegram-bot)   │
└──────────────────────────────────────────────────────────────────────┘
                 │  updates / replies / documents / callbacks
                 ▼
┌──────────────────────────────────────────────────────────────────────┐
│ LAYER 2 — CONVERSATION  (main.py)                                    │
│ ConversationHandler, 12 states                                       │
│   NAME → PHONE → GENDER → AGE → TOPIC → PREV_THERAPY → PREV_DETAIL   │
│   → EXPECTATION → PREFERRED_GENDER → BRANCH → ASK_GHQ → GHQ_QUESTION  │
│ Separate admin surface: /admin /stats /export /upload /broadcast ... │
│ Separate broadcast ConversationHandler (registered first)             │
└──────────────────────────────────────────────────────────────────────┘
                 │  user_info dict                    ▲
                 ▼                                    │
┌──────────────────────────────────────────────────────────────────────┐
│ LAYER 3 — AI ENGINE  (internal_ai_engine.py + ghq_analyzer.py)        │
│ SpiralMatchEngine.match()   hard filters → weighted scoring → top 2  │
│ concept extraction           free text → clinical concepts            │
│ name normalization / age     fuzzy matching, Persian-numeral parsing  │
│ learning loop                ai_knowledge.db → concept weights       │
└──────────────────────────────────────────────────────────────────────┘
                 │  read / write
                 ▼
┌──────────────────────────────────────────────────────────────────────┐
│ LAYER 4 — STORAGE  (local files, no server)                          │
│ user_records.db   users · user_requests · consultants · upload_history │
│ appointments.db   appointments (crawler output)                       │
│ ai_knowledge.db   concept_feedback (learning counters)               │
│ consultants_profile_full.json   the counselor dataset the engine reads│
│ mapping.json      counselor name → profile URL                       │
└──────────────────────────────────────────────────────────────────────┘
```

**Layer 1 → 2.** `main.py` builds the application with
`Application.builder().token(BOT_TOKEN).base_url("https://tapi.bale.ai/bot")` — the only reason
this project can reuse the Telegram library is that Bale speaks a compatible Bot API dialect.

**Layer 2 → 3.** The conversation collects answers into `user_data_cache[uid]`, and `_recommend()`
packs them into one flat `user_info` dict that `SpiralMatchEngine.match()` understands. The engine
knows nothing about chats, keyboards, or messages; it takes a dict and returns a list of dicts.

**Layer 3 → 4.** The engine reads the counselor dataset (JSON) and the appointment table (SQLite);
the learning weights live in a third SQLite file. Nothing in layer 3 talks to the network.

---

## Component diagram

```mermaid
graph TD
    U["User (Bale client)"] -->|"messages"| BOT["main.py<br/>ConversationHandler"]
    BOT -->|"user_info dict"| ENG["SpiralMatchEngine<br/>(internal_ai_engine.py)"]
    BOT -->|"28 answers"| GHQ["ghq_analyzer.py<br/>calculate_ghq_scores"]
    GHQ -->|"scores"| ENG
    BOT -->|"write request"| UDB[("user_records.db<br/>users · user_requests<br/>consultants · upload_history")]
    ENG -->|"read profiles"| PJ[("consultants_profile_full.json")]
    ENG -->|"count free slots"| ADB[("appointments.db<br/>appointments")]
    ENG -->|"read / write weights"| LDB[("ai_knowledge.db<br/>concept_feedback")]
    ADM["Admin"] -->|"/admin /stats /export /upload /broadcast /feedback"| BOT
    SCH["APScheduler<br/>every 2 hours"] --> CRAWL["crawler.py"]
    CRAWL -->|"scrape team page"| WEB["the center's team page<br/>(CENTER_TEAM_URL)"]
    CRAWL -->|"free slots"| ADB
    CRAWL -->|"name → URL"| MAP[("mapping.json")]
    MAP -->|"profile link"| BOT
    UPL["/upload (xlsx)"] -->|"convert + replace"| PJ
    UPL -->|"engine.reload()"| ENG
    UPL -->|"replace rows"| UDB
    LDB -.->|"get_learning_weight()<br/>re-weights future matches"| ENG
    ENG -.->|"top 2 + reasons"| BOT
    BOT -->|"recommendation"| U
    ADM -->|"/feedback <concept> <counselor> <yes|no>"| LDB
```

The dashed edges are the learning loop: every rating an admin leaves becomes a weight that changes
the *next* person's shortlist.

---

## End-to-end data flow of one session

1. **Intake** — `main.py` handlers write each answer into `user_data_cache[str(uid)]`.
   The phone step also calls `user_db.validate_phone_and_get_count()`, which returns the visit
   number and rejects a phone number already registered under a different name.
2. **Concept extraction** — `main.py` concatenates `topic` and `expectation` into one lowercase
   string. `internal_ai_engine.match()` scans it against `EXPANDED_SYNONYMS` and collects every
   matching clinical concept into `triggered_concepts`. (`_concept_from_topic()` does the same
   job for a single topic string when the learning loop records an event.)
3. **GHQ-28 (optional)** — answers arrive as 0-based option indices; `calculate_ghq_scores()` sums
   four subscale windows and a total; `interpret_score()` labels each subscale; `get_ghq_message()`
   renders the user-facing result. The score dict is stored in the session cache and handed to the
   engine as `ghq_scores`.
4. **Hard filters** — gender, branch, age bounds, and the legal-specialty guard reduce the roster to
   candidates (see below).
5. **Weighted scoring** — every surviving candidate gets a score built from keyword overlap,
   concept-specific boosts, GHQ-driven boosts, an ability coefficient, and live availability.
6. **Ranking** — scores are sorted descending and the **first two** are returned, each with a
   human-readable `reason` string assembled from the boosts that actually fired.
7. **Feedback write-back** — `user_db.save_user_consultation()` writes the intake, the GHQ JSON, and
   the recommendations into `user_records.db`, and bumps the visit counter. Then
   `record_learning_event()` writes a **positive** signal for each recommended counselor against the
   concept detected from the topic — so the engine starts learning from the traffic it already has.

---

## Storage

| File | Purpose | Written by |
|---|---|---|
| `user_records.db` | `users` (one row per phone, with visit counter), `user_requests` (one row per consultation, including GHQ JSON and the recommendation list), `consultants` (the currently loaded counselor roster), `upload_history` (one row per spreadsheet upload) | `user_db.py` — `save_user_consultation()`, `replace_consultants()` |
| `appointments.db` | `appointments` — one row per free slot: `counselor_name, date, time, room, status, branch, fetched_at` | `crawler.py` — `crawl_available_slots()` |
| `ai_knowledge.db` | `concept_feedback` — one row per *(counselor × concept)* with positive/negative counters | `internal_ai_engine.py` — `_record_concept_feedback()` |
| `consultants_profile_full.json` | The counselor dataset the engine reads: name, ability, location, education/experience, general areas, specializations, detailed topics, age range, license, notes | `excel_to_json.py` (one-shot) and the `/upload` flow (`_process_consultants_excel_sync()`) |
| `mapping.json` | Counselor name → profile URL on the public team page | `crawler.scrape_team_list()` on every crawl; `build_clean_mapping.py` as an offline alternative |

Notes worth knowing:

* `user_records.db` and `appointments.db` paths come from `config.py`; **`ai_knowledge.db` is defined
  inside `internal_ai_engine.py`** as `LEARNING_DB` — it is the one database path that is not in
  `config.py`.
* All three databases are plain SQLite files, gitignored via `*.db`, and are meant to be backed up
  as files (see [Setup and Deployment](Setup-and-Deployment#5-production-checklist)).
* The crawler takes a lock file (`CRAWLER_LOCK = BASE_DIR / "crawler.lock"` in
  `config.py`) so the scheduled, startup and manual crawls cannot overlap; a lock older
  than `LOCK_STALE_SECONDS` (3600) is treated as abandoned.

---

## The two-pass ranking algorithm

`SpiralMatchEngine.match()` is deliberately split in two: **pass 1 decides who is allowed**, and
**pass 2 decides who is best**. Mixing the two is the classic way a recommender starts
recommending people the user explicitly excluded.

### Pass 1 — hard filters

Filters run against the indexed profile fields, in this order:

| # | Filter | Rule | Source |
|---|---|---|---|
| 1 | **Gender** | If the user picked "خانم"/"زن", only `gender == "خانم"` survives; "آقا"/"مرد" only matches "آقا". "فرقی ندارد" filters nothing. | `user_info["preferred_gender"]` vs `p["gender"]` |
| 2 | **Branch** | Active only when the chosen branch is `"ظفر"` or `"خیابان ایران"`. A counselor whose `location` is `"هر دو"` always passes; otherwise the chosen branch must appear inside the `location` string. | `user_info["branch"]` vs `p["location"]` |
| 3 | **Age bounds** | Only when the user's age is known (`> 0`): `age_min - 1 ≤ user_age ≤ age_max + 1`. The one-year slack on each side absorbs off-by-one data-entry errors in the spreadsheet. | `p["age_min"]`, `p["age_max"]` from `parse_age_bounds_perfect()` |
| 4 | **Legal-specialty guard** | Unless the request triggered the `حقوقی` concept, a counselor is dropped when `education_experience` contains "وکالت" **or** their only specialization is exactly `["مشاوره حقوقی خانواده"]`. | `is_legal_request` flag |

**Fallback ladder.** If pass 1 produces an empty list, the engine degrades in two documented steps
rather than showing the user nothing:

1. **Age relaxation** — the age filter is dropped; gender, branch and the legal guard still apply.
2. **Age and branch relaxation** — only the gender filter and the legal guard remain, so the user always
   receives an answer. The cost is that a strict "only women, 18+" request may return counselors
   outside that preference; the trade-off is deliberate (an empty screen is a worse outcome than a
   looser match, and the result card always explains the match).

### Pass 2 — weighted scoring

Every surviving candidate starts at `score = 0.0` and accumulates:

| Signal | Points | Notes |
|---|---|---|
| Keyword overlap | **+12.0** per user word (length > 2) found in the profile's precomputed `search_text` | The generic relevance term |
| "جنس مخالف" expertise | **+50** | Topic *and* profile both mention it |
| Sexual health / couple sex therapy | **+45** | |
| Academic guidance / کنکور / major choice | **+45** | |
| Learning disorders & ADHD | **+45** | |
| `حقوقی` concept | **+80** | Family-law counselling |
| `پزشکی_روانپزشکی` concept | **+80** | Psychiatry-capable counselors |
| `والد_فرزند` concept | **+50** | |
| `ارتباط_تعارض` concept | **+45** | |
| `نوجوان_جوان` concept *or* age 12–19 | **+35** | |
| `کودک` concept *or* age 1–11 | **+40** | |
| `زوج_ازدواج` concept | **+45** | |
| `افسردگی` concept | **+40** | |
| `وسواس` concept | **+45** | |
| `اضطراب` concept | **+40** | |
| `توسعه_فردی` concept | **+35** | |
| High GHQ risk + psychiatrist profile | **+25** | `total ≥ 43` or `depression ≥ 15` |
| High GHQ risk + clinical/therapist profile | **+15** | |
| Depression subscale ≥ 12 | **+1.5 per point** | Scales the depression boost continuously |
| Anxiety subscale ≥ 12 | **+1.5 per point** | |
| Ability coefficient | **`ability × 6.0`** | `ability ∈ {1.0, 2.0, 3.0}` from the spreadsheet |
| Live availability | **`min(free_slots × 3.0, 20.0)`** | Only when `free_slots > 0`; caps at 20 so availability can never dominate the clinical signal |

Then the **learning multiplier** is applied:

```
concept_boost = Π get_learning_weight(counselor, concept)   for every triggered concept
final_score    = score × concept_boost
```

Scores are sorted descending and **the top two** are returned. Each result carries the counselor's
name, final score, ability, free-slot count, gender, location, and a `reason` string built from the
first two boosts that fired for that candidate (falling back to a generic sentence).

The full breakdown, with code, is on the [Matching Engine](Matching-Engine) page.

---

## What is cached, and what is hot-reloaded

| Thing | Lifetime | Notes |
|---|---|---|
| **Indexed profiles** (`engine.profiles`) | Process lifetime | Built once when `SpiralMatchEngine()` is constructed at import time. Each entry gets a precomputed lowercase `search_text` (education, general areas, specialization keys *and* values, detailed topics, license, notes) and `active_specs` — this is what makes per-candidate scoring cheap. |
| **Profile dataset** (`consultants_profile_full.json`) | Reloaded on demand | `engine.reload()` re-reads the file and re-indexes it. Triggered by a successful `/upload`. **No bot restart needed.** |
| **`consultants` table** (`user_records.db`) | Replaced wholesale | `replace_consultants()` deletes every row and re-inserts the new set, then reports added/removed names to the uploader and to the other admins. |
| **Appointment slots** (`appointments.db`) | Refreshed every 2 hours | Read live by the engine on every match — never cached in Python. |
| **Learning weights** (`ai_knowledge.db`) | Read live on every match | `get_learning_weight()` opens a fresh connection per call, so a rating takes effect on the very next recommendation. |
| **`mapping.json`** | Re-read per lookup | `_profile_url()` opens the file for each recommendation; the crawler rewrites it on every crawl. Falls back to a synthesized `{CENTER_BASE_URL}/team/<name>.html` URL. |
| **Intake answers** (`user_data_cache`) | One session | Keyed by chat id, popped as soon as the recommendation is sent. |
| **Per-chat UI state** (`context.user_data`) | One chat | `ghq_answers`, `ghq_index`, `br_chat_id`/`br_msg_id`, `awaiting_consultants_file`, `_in_main_conv`. |
| **Admin sessions** (`_admin_sessions`) | 4 hours, in memory | `uid → login timestamp`. Not persisted: a bot restart logs every admin out, and the 4-hour TTL is enforced on every privileged command. |
| **Crawl schedule** | The whole process | APScheduler `interval` job, hours = `CRAWLER_INTERVAL_HOURS` (2), plus one crawl fired at startup from `post_init`. |

---

## The crawler, briefly

`crawler.py` targets the center's public team page (`CENTER_TEAM_URL`, default `https://example.com/team/`):

1. `scrape_team_list()` reads `h4 a` links, writes `mapping.json`.
2. For each counselor page, the free-slot table is read first (`table#report` or `table.table`,
   rows with `data-status="free"`, a `schedules_edit` link in the third column).
3. Only if no free rows are found does it fall back to page-text statuses: `no_available`,
   `phone_only`, `waiting`, `no_table`.
4. `fetch_page()` tries the default route first, then — after a 3-second backoff — a direct
   connection with proxies disabled, so a dead VPN client cannot take the crawler down.
5. After **5 consecutive network errors** the crawl aborts and the previous data is left intact,
   rather than wiping the availability table.

---

## See also

* [Matching Engine](Matching-Engine) — the code behind the two passes.
* [GHQ-28 Screening](GHQ-28-Screening) — where the scores come from.
* [Admin Panel](Admin-Panel) — the operational surface.
