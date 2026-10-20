# Contributing

This project mixes conversation design, clinical screening logic, and a matching engine, so
changes are reviewed carefully. This page describes the conventions the codebase actually follows
and the workflows you need for the four most common kinds of contribution.

The repository's own `CONTRIBUTING.md` covers the ground rules — this page explains **how the code
is written** so your patch looks like it belongs.

---

## The four rules that matter most

1. **Never commit a secret.** No tokens, no `.env`, no database, no spreadsheet of real clients.
2. **Code, comments and documentation in English. User-facing strings in Persian.**
3. **GHQ-28 wording and scoring may not change without citing the source.**
4. **The bot never states a diagnosis.** It screens and it matches; a human decides.

---

## Development setup

```bash
git clone https://github.com/Mohammad-Hasan-Kaman/ai-counseling-bot.git
cd ai-counseling-bot

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt
cp .env.example .env             # add a TEST bot token and your own Bale id
python main.py
```

> **Use a test bot token, never the production one.** Two processes polling the same token will
> fight over updates (`Conflict: terminated by other getUpdates request`), and a test run will
> write into the production databases.

There is **no automated test suite** in the repository. That is a gap, and adding one is a
welcome contribution — see [Testing the engine](#testing-the-engine-without-the-bot).

---

## Code style, as observed

| Convention | What it looks like in the code |
|---|---|
| **English code, Persian strings** | Docstrings and comments are English (`"""Fetch a website page with resilience..."""`); every message sent to a user is Persian (`"لطفاً سن خود را تنها به صورت عدد وارد فرمایید:"`). |
| **UTF-8 header** | Every module starts with `# -*- coding: utf-8 -*-`, because the source contains Persian literals. |
| **4-space indent, no tabs** | Standard Python. |
| **Type hints used sparingly** | Public helpers carry them (`def get_consultant_gender(name: str) -> str:`, `def calculate_ghq_scores(answers) -> dict:`), and every handler is typed `async def x(update: Update, context: ContextTypes.DEFAULT_TYPE)`. Small internal helpers are left untyped. **Match the surrounding file** rather than re-annotating a module. |
| **Plain data structures** | `dict` and `list` everywhere, no dataclasses, no pydantic, no ORM. The engine returns plain dicts that are easy to serialise into SQLite. |
| **Logging, not print** | `log = logging.getLogger(__name__)` and `log.info(...)` / `log.warning(...)`. (`excel_to_json.py` is the one exception — it is a standalone script and prints its result.) |
| **Comments explain *why*** | e.g. `# Deterministic branch filter (like gender): only counselors practicing at the selected branch`, `# Fallback pass 2 (gender only): the last line of defense so the user always gets an answer`. |
| **Section separators** | `main.py` divides the file with banner comments: `# ── Admin panel: broadcast (standalone ConversationHandler) ───`. |
| **Constants at the top** | `config.py` holds every path and every tunable; modules import from it rather than hard-coding paths. |
| **No third-party magic** | The engine, the GHQ scorer and the database layer use only the standard library (plus `pandas`/`openpyxl` for the Excel pipeline). |

### The one hard technical constraint

The code uses **PEP 604 unions** (`str | None`, `tuple[str, str]`) without
`from __future__ import annotations`. They are therefore evaluated at import time, which means
**Python 3.10+ is required** even though the README badge says 3.9+. Do not "fix" this by adding
`from __future__ import annotations` to a single file — that changes the semantics of the
annotations in that file only, and the project should either target 3.10+ consistently or move
the whole codebase to `Optional[...]` in one dedicated change.

---

## The data pipeline

Two independent data flows feed the bot. Neither is in git (the generated files are ignored), so
everything here is about *reproducing* them locally.

### Flow A — the counselor roster (Excel → JSON)

```text
counselors_*.xlsx  ──(excel_to_json.py)──▶  consultants_profile_full.json  ──▶  SpiralMatchEngine
        │
        └──(via /upload at runtime)──▶  user_records.db : consultants
```

`excel_to_json.py` is **positional**, not header-driven. It reads the sheet with `header=None`,
treats row 0 as a title and row 1 as the header, and starts reading data at row 2:

| Column index | Field | Notes |
|---|---|---|
| 1 | `ability` | Must be `1`, `2` or `3`; anything else is reset to `2.0` |
| 2 | `name` | Rows with an empty name are skipped |
| 3 | `location` | Defaults to `هر دو` |
| 4 | `education_experience` | |
| 5–17 | general areas | The header of each column is read from row 1 (falling back to row 0) |
| 18 | `general_area` | Free-text |
| 19–30 | detailed topics | Header from row 1, falling back to row 0 |
| 31 | `detailed_topics` | Free-text |
| 32 | `age_range` | Free-text, parsed by `parse_age_bounds_perfect()` |
| 33 | `license` | |
| 34 | `notes` | |

The output is a JSON list of profile dicts, and the specialisation columns are merged into a
single `specializations` dictionary (`{**general_dict, **detailed_dict}`).

Run it against your own file:

```bash
python -c "from excel_to_json import convert_excel_to_json; print(convert_excel_to_json('my_roster.xlsx'))"
```

`convert_excel_to_json()` returns the number of extracted counselors and prints
`تعداد N مشاور با موفقیت در ... ذخیره شد.`

### Flow B — the profile-page map (HTML → mapping.json)

```text
team.html  ──(extract_links_from_html.py)──▶  consultant_links.json
teamlinks.html  ──(build_clean_mapping.py)──▶  mapping.json  ──▶ booking links in the reply
```

* `extract_links_from_html.py` pulls profile URLs out of a saved copy of the team page with a
  regular expression and writes `consultant_links.json`.
* `build_clean_mapping.py` parses `teamlinks.html` with BeautifulSoup, selecting `.team-item`
  elements, taking the link from `.image a` and the name from `.name h4`, and writes
  `mapping.json` — the name → profile-URL map.

`mapping.json` is **committed** to the repository, and `main.py::_profile_url()` uses it to build
the "مشاهده نوبت‌ها و رزرو در سایت" link in the recommendation card. If the clinic's website
changes its URL scheme, this file must be regenerated and committed.

> **`load_clean.py` does not run as it stands.** The script references `DB_PATH` (lines 7, 8, 11)
> without defining it and calls `sqlite3.connect()` without importing `sqlite3`; it also reads
> `data/همکاران نیک روان.xlsx`, a path that is not in the repository. It is a leftover from an
> earlier data model. If you want to revive it, do it as a self-contained change: define the
> path, import the module, and give it a documented output. The **live** database the bot uses is
> `user_records.db`, maintained by `user_db.py` — not by this script.

---

## Adding a synonym

The concept dictionary is `EXPANDED_SYNONYMS` in `internal_ai_engine.py`: a dict of
**11 clinical concepts**, each mapping to a list of Persian (and a few English) keywords.

```python
EXPANDED_SYNONYMS = {
    "والد_فرزند": [
        "پدر", "مادر", "بابا", "مامان", "والد", ...
    ],
    "ارتباط_تعارض": [
        "اختلاف", "حرف", "گفتگو", ...
    ],
    ...
}
```

### To add a keyword to an existing concept

1. Find the concept in `EXPANDED_SYNONYMS`.
2. Append the word to its list.
3. Check that the new word is not a substring of a *different* concept's word in a way that would
   mis-trigger: matching is a plain substring test (`kw in user_topic`), so `"غم"` also matches
   inside longer words.
4. If the new keyword should also drive a scoring boost, check the boost block in `match()` — the
   boosts are keyed on the **concept**, and their profile-side keyword lists are separate.

```python
"اضطراب": [
    "استرس", "دلشوره", "نگرانی", ... , "اضطراب", "بیقراری",
    "تپش قلب", "heart palpitations",   # ← new
],
```

### To add a whole new concept

1. Add the key and its keyword list to `EXPANDED_SYNONYMS`.
2. Add a **boost block** in `SpiralMatchEngine.match()` if the concept should influence the
   ranking, following the existing shape:

   ```python
   if "my_concept" in triggered_concepts:
       if any(w in text for w in ["keyword1", "keyword2"]):
           score += 45.0
           reasons.append("تخصص در …")   # Persian, user-facing
   ```
3. Add the concept to `FEEDBACK_CONCEPTS` in `main.py` if admins should be able to rate it with
   `/feedback`. The number you pick becomes permanent in the admin's mental model, so append
   rather than renumber.
4. Note that `record_feedback_direct()` **refuses** concepts that are not in
   `EXPANDED_SYNONYMS` — the dictionary is the single source of truth for what can be learned.

> `_concept_from_topic()` returns the **first** concept that matches, in dictionary order, and it
> is used only by the automatic learning path. The main ranking path scans **all** concepts, so a
> topic can trigger several at once. Be aware of the difference when you test.

---

## Adding a GHQ question safely

`ghq_analyzer.py` holds `GHQ_QUESTIONS` (28 items) and `SUBSCALES` (four **contiguous index
ranges**):

```python
SUBSCALES = {
    "somatic":    [0, 1, 2, 3, 4, 5, 6],
    "anxiety":    [7, 8, 9, 10, 11, 12, 13],
    "social":     [14, 15, 16, 17, 18, 19, 20],
    "depression": [21, 22, 23, 24, 25, 26, 27],
}
```

Because the ranges are **positional**, the order of `GHQ_QUESTIONS` is part of the data
structure, not a presentation detail.

### If you replace a question with an equivalent one (same count, same subscale)

1. Edit the text in place — do not move it.
2. Keep the **same four options** and the same polarity ("more = worse").
3. Update the subscale label in `get_ghq_message()` if the meaning changed.
4. Cite the source of the new wording in the PR description.

### If you add or remove a question (the count changes)

1. Insert or delete the item in the **correct subscale block** — the four blocks must stay in
   the order somatic → anxiety → social → depression, because `SUBSCALES` indexes them
   positionally.
2. **Recompute every range in `SUBSCALES`** so that each block still has exactly the items that
   belong to it.
3. Re-check the maximum per subscale (7 items × 3 = 21) and the interpretation thresholds in
   `interpret_score()` — they assume 7 items per subscale.
4. Re-check `admin_tools._ghq_status()`, which bands the **total** (0–84). A different item
   count changes the maximum and therefore the meaning of every threshold.
5. Update the table in [GHQ-28 Screening](GHQ-28-Screening).

> The `depression` subscale contains the self-harm items. Do not remove, reword, or re-order them
> without an explicit clinical citation — and note that their option scale runs from "هرگز"
> (never) to "قطعا چنین است", which is the reverse of the "بیش از معمول" style used elsewhere.

---

## Testing the engine without the bot

`SpiralMatchEngine` has no framework dependencies, so it can be exercised directly:

```python
from internal_ai_engine import SpiralMatchEngine

engine = SpiralMatchEngine()
print(len(engine.profiles))          # how many counselors are indexed

for r in engine.match({
    "age": 34,
    "preferred_gender": "خانم",
    "branch": "خیابان ایران",
    "topic": "مشکل با پدر و مادرم دارم و خیلی استرس می‌گیرم",
    "expectation": "می‌خواهم یک روان‌شناس خانم داشته باشم",
}):
    print(r["name"], r["score"], r["reason"])
```

Useful checks for a change to the engine:

| Change | How to check it |
|---|---|
| A new concept or synonym | Feed a topic that should trigger it and confirm the concept appears in the score reasons. |
| A changed boost value | Print the ranking before and after; the order must be explainable. |
| A changed hard filter | Try a case that should now pass and one that should now fail. |
| A changed name-matching rule | Call `names_match()` with the old and the new spelling of the same name. |
| A changed age parser | Call `parse_age_bounds_perfect()` with the strings that appear in the roster. |

The engine writes to `ai_knowledge.db` when learning events are recorded, so run throwaway
experiments against a copy of the data directory, not the live one.

---

## What a good pull request looks like

```markdown
## What
One paragraph: the behaviour that changes.

## Why
The user-facing or operational problem it solves.

## Before / after
For engine changes: the recommendation list before and after, with the inputs that produced it.
For conversation changes: the Persian message before and after.

## Checklist
- [ ] `python -m py_compile *.py` passes
- [ ] No secrets, tokens, `.env`, databases or Excel data in the diff
- [ ] New user-facing strings are Persian and read correctly right-to-left
- [ ] README / docs updated if the behaviour changed
```

* **Engine work** should include a before/after example of a recommendation list, so the reviewer
  can judge the ranking change.
* **Conversation flow** work should keep the Persian strings intact and make sure the keyboard
  still offers the **شروع مجدد** ("start over") button at every step.
* **One concern per PR.** A change to the GHQ wording, a change to the ranking weights and a
  change to the admin panel are three reviews, not one.

---

## The secrets rule

`.gitignore` already excludes `.env`, `*.db`, `*.sqlite3`, `*.xlsx`, `consultants_profile_full.json`,
`team.html`, `teamlinks.html` and `crawler.lock`. **Do not rely on that as your only protection.**

* Never `git add -f` an ignored file.
* Never paste a token, a phone number, a client name or a screenshot of a real conversation into
  an issue, a PR, or a commit message.
* If a secret is ever committed, **rotate it first** and then clean the history. Deleting the
  commit does not un-publish a credential that was already pushed.

---

## Reporting a bug

Open an issue with:

1. What you did, what you expected, what actually happened.
2. Your Python version and OS.
3. Steps to reproduce — **with tokens, phone numbers and user ids removed**.
4. The relevant log line, if there is one. The bot logs every crawl attempt and every unhandled
   error.

---

## Safety rules for this project

This tool touches mental-health screening. Never:

* change GHQ-28 wording or scoring without citing the source;
* make the bot state or imply a medical diagnosis;
* commit real user data, even anonymised-looking data;
* add a feature that sends client data to a third party without an explicit decision of the
  clinic — the current design keeps every byte on the machine that runs the bot.

By contributing you agree that your work is released under the
[MIT License](https://github.com/Mohammad-Hasan-Kaman/ai-counseling-bot/blob/main/LICENSE).

---

## License

**MIT** — Copyright (c) 2026 Mohammad Hasan Kaman. The full text is in
[`LICENSE`](https://github.com/Mohammad-Hasan-Kaman/ai-counseling-bot/blob/main/LICENSE) in the
repository root.

---

## See also

* [Architecture](Architecture) — where the code you are about to change lives.
* [Matching Engine](Matching-Engine) — the ranking internals.
* [GHQ-28 Screening](GHQ-28-Screening) — the scoring rules you must not break.
* [Troubleshooting](Troubleshooting) — how the maintainers diagnose problems.
