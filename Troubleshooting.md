# Troubleshooting

Symptoms you will actually meet, what causes them in this codebase, and what to do.

---

## Quick triage

| Where it fails | Go to |
|---|---|
| The bot does not start at all | [Startup and dependencies](#startup-and-dependencies) |
| The bot starts but nobody can talk to it | [Bot and network](#the-bot-starts-but-does-not-answer) |
| An admin command is refused | [Admin access](#admin-access-problems) |
| The bot runs but recommends nobody | [Roster and data](#roster-and-data-problems) |
| The crawl finds nothing | [Crawler](#crawler-problems) |
| The user is stuck in a question | [Conversation and input](#conversation-and-input-problems) |
| An export or a broadcast fails | [Admin operations](#admin-operations) |

---

## Startup and dependencies

| Symptom | Cause | Fix |
|---|---|---|
| `telegram.error.InvalidToken: Not enough tokens...` / the process exits immediately | `BOT_TOKEN` is empty or malformed. `config.py` reads it with `os.getenv("BOT_TOKEN", "")` — an **empty default**, so a missing token does not fail at import, it fails when the client is built. | Set `BOT_TOKEN` in `.env` (or the service environment) and restart. Get a fresh token from the Bale bot manager if in doubt. |
| The token is rejected although it looks right | A **stray newline or space** copied along with the token (very common when the value is pasted from a mail or a `.env` editor that appends a line break). | Put the token in quotes or strip it: `BOT_TOKEN=123456:ABC-DEF`. Verify with `python -c "import config; print(repr(config.BOT_TOKEN))"` — it must print without `\n`. |
| `InvalidToken` even though `.env` exists | The file is not where the process looks. `load_dotenv()` searches from the **current working directory** upwards, and `BASE_DIR` is the *script's* directory. | Run the bot from the repository root, or set the variables in the service environment instead of relying on `.env`. |
| `ModuleNotFoundError: No module named 'telegram'` (or `pandas`, `openpyxl`, `dotenv`, `apscheduler`, `bs4`) | The virtual environment is not active, or `pip install -r requirements.txt` was never run. | `source .venv/bin/activate` (Windows: `.venv\Scripts\activate`) then `pip install -r requirements.txt`. |
| `ModuleNotFoundError: No module named 'httpx'` | `httpx` is imported inside the upload handler. It normally arrives as a dependency of `python-telegram-bot`, but a hand-pinned environment can miss it. | `pip install httpx`. |
| `TypeError: unsupported operand type(s) for \|: 'type' and 'NoneType'` on import | **Python 3.9.** The code uses PEP 604 unions (`str | None`, `tuple[str, str]`) without `from __future__ import annotations`, so they are evaluated at import time. | Use **Python 3.10+** (`python --version`). The README badge says 3.9+; the code needs 3.10+. |

---

## The bot starts but does not answer

| Symptom | Cause | Fix |
|---|---|---|
| `Conflict: terminated by other getUpdates request; make sure that only one bot instance is running` | **Two processes are polling with the same token** — e.g. the old service was not stopped, or a development copy is running beside production. | Stop the other process. Only one instance may poll a given token. Use a separate token for development. |
| The bot answers `/start` but not on other messages | The message is not a private chat message, or it was sent while the intake conversation was in a different state. | The intake expects replies in order; use the **شروع مجدد** button (or `/start`) to reset. |
| `NetworkError: Connection reset by peer` / intermittent drops | A VPN or an unstable proxy in front of the host. The global error handler in `main.py` recognises transient `NetworkError`s ("disconnected" / "timed out"), logs them in one line, and lets PTB retry. | Check the proxy; the crawler already has a direct-connection fallback, but the **bot API** connection does not. |
| The bot is silent for minutes at a time | The host sleeps, or the network drops during long polling. | Disable sleep on the server, keep the process under a supervisor with `Restart=always`. |

---

## Admin access problems

| Symptom | Cause | Fix |
|---|---|---|
| "❌ دسترسی غیرمجاز" (unauthorized) for every admin command | Your Bale user id is not in `ADMIN_USER_IDS`. The id check happens **before** the password check. | Send `/myid` to the bot, add the number to `ADMIN_USER_IDS` (comma-separated) in `.env`, and **restart** — the variable is read once at import. |
| `ADMIN_USER_IDS` is set but the bot still refuses | Whitespace or a trailing comma. The parser is `{int(x) for x in ...split(",") if x.strip()}`, so spaces are fine, but a non-numeric value raises `ValueError` at import and the bot never starts — read the traceback. | Use digits only, separated by commas: `123456789,987654321`. |
| "❌ رمز عبور نادرست است" (wrong password) | The password in `.env` does not match what you typed, or the process is still running with the **old** value — `ADMIN_PANEL_PASSWORD` is read at import time. | Update `.env` and restart the process. Compare with `python -c "import config; print(repr(config.ADMIN_PANEL_PASSWORD))"`. |
| The admin session expired mid-task | The TTL is **4 hours** (`ADMIN_SESSION_TTL = 4 * 3600`), and sessions live in memory. | Send `/admin <password>` again. |
| Everyone is logged out after a restart | `_admin_sessions` is a plain in-memory dict; it does not survive a process restart. | Expected behaviour. Nothing to fix. |
| `/upload` is ignored and the bot says "ℹ️ برای ارسال فایل اکسل مشاوران ابتدا دستور `/upload` را اجرا کنید." | The document arrived without a preceding `/upload`, so `awaiting_consultants_file` was never set. | Run `/upload` first, then send the file. |
| The file upload is rejected: "⚠️ لطفاً فقط فایل اکسل (.xlsx) ارسال فرمایید." | The extension check is `fname.endswith((".xlsx", ".xlsm"))` on the lower-cased name. `.xls` and `.csv` are not supported. | Export as `.xlsx`. |

---

## Roster and data problems

| Symptom | Cause | Fix |
|---|---|---|
| The bot completes the intake and recommends **nobody** | `consultants_profile_full.json` does not exist, so `engine.profiles` is empty. The file is **git-ignored** — it is not in the repository, by design. | Upload the roster with `/upload` (it converts the spreadsheet and hot-reloads the engine), or run `python excel_to_json.py` with the correct source file. |
| `python excel_to_json.py` prints "فایل اکسل در مسیر ... یافت نشد" and returns 0 | `EXCEL_FILE` defaults to a **specific hard-coded filename** (`مشاوران مرکز ویرایش 22 مرداد 1405 (3) (2).xlsx`) that is not in the repository. | Call the function with your own path: `python -c "from excel_to_json import convert_excel_to_json; convert_excel_to_json('my_roster.xlsx')"`. |
| The upload succeeds but extracts **0 counselors** | The converter is **positional**, not header-driven: it reads row 1 as the header, starts at row 2, and expects the name in **column index 2**, ability in index 1, location in 3, education in 4, general areas in 5–17, detailed topics in 19–30, age range in 32, license in 33, notes in 34. A reordered sheet produces empty names, which are skipped. | Keep the original column order, or adjust `excel_to_json.py` before uploading. Verify the count in the upload report ("ردیف‌های استخراج‌شده از اکسل"). |
| Every counselor shows ability `2.0` | The ability column must contain `1`, `2` or `3`; any other value is silently reset to `2.0`. | Fix the spreadsheet values. |
| The recommendations look wrong after an upload | The roster is **replaced wholesale** — a counselor missing from the new file is gone from the database. | Upload the complete roster, and read the "➕/➖ مشاوران جدید / حذف‌شده" lines in the report. |
| `sqlite3.OperationalError: database is locked` | Two processes are writing the same `.db` at once — typically a leftover second instance of the bot, or a manual SQLite editor open on `user_records.db` while the bot runs. | Close the other process. The code opens and closes a connection per query, so contention only happens across processes. |
| The Excel export opens with empty cells where values should be | `None` and the literal `"None"` are converted to empty cells by design (`_clean()` in `admin_tools.py`). | Not a bug — but if a value is genuinely missing, fix it in the roster and re-upload. |

---

## Crawler problems

| Symptom | Cause | Fix |
|---|---|---|
| The crawl reports **0 free slots** | One of three: the site is unreachable, the proxy is unstable, or the page markup changed. The crawler tries the **system proxy first**, then — after a 3-second backoff — retries **directly with the proxy bypassed** (`DIRECT_PROXIES = {"http": None, "https": None}`), with a 15 s timeout and at most 2 attempts per URL. | Read the log line "⚠️ تلاش ۱ برای ... ناموفق بود" to see which route failed. Test `https://nikravan.org/team/` manually. If the HTML changed, the `data-status="free"` lookup in `crawler.py` no longer matches. |
| The crawl finds the team page but no counselors | `scrape_team_list()` extracts profile links from the team page; if the link markup changed, the list is empty. | Compare the current page against `references/site-structure-reference.html` (the saved reference copy in the repository). |
| `crawler.lock` is left behind after a crash | `CRAWLER_LOCK` is **defined in `config.py` and listed in `.gitignore`, but the crawler never creates or reads it** — there is no lock file in the current implementation. | Deleting it is harmless. Do not rely on it to prevent concurrent crawls. |
| Two crawls overlap | The manual `/crawl` and the 2-hourly scheduled job share a `ThreadPoolExecutor(max_workers=2)`, and there is no mutual exclusion. | Avoid firing `/crawl` right on top of the scheduled run. If you need real exclusion, implement it with `CRAWLER_LOCK` (the constant and the git-ignore entry are already there). |
| The crawl is slow | One request per counselor profile with `CRAWLER_DELAY_SECONDS = 1` between them. With ~24 counselors this is roughly half a minute plus the network time. | Expected. Lower the constant in `config.py` only if the site tolerates it. |

---

## Conversation and input problems

| Symptom | Cause | Fix |
|---|---|---|
| The user types "۳۵ سال" for their age and the bot keeps asking | The age handler accepts **digits only**: it translates Persian digits to ASCII and then requires `text.isdigit()`. The word "سال" makes it fail. | Type the number alone: `۳۵` or `35`. |
| The user types "09121234567" and it is accepted | Correct — Persian digits are translated first, and the number must be **11 digits starting with `09`**. | — |
| "⚠️ شماره تماس نامعتبر است" | The number is not 11 digits or does not start with `09`. | Re-enter it. Persian digits are fine. |
| "⚠️ خطای احراز هویت شماره تماس" | That phone number is already registered under a **different name**. The check compares the normalised (whitespace-collapsed, lower-cased) names. | Use the same name as the first registration, or a different number. |
| A counselor's name does not match — `ي` vs `ی`, `ك` vs `ک`, extra ZWNJ, a title | `normalize_counselor_name()` removes the titles `آقای` / `خانم` / `دکتر` / `دكتر` / `اپراتور…`, unifies `ي`→`ی` and `ك`→`ک`, converts ZWNJ and other zero-width spaces to a normal space, and collapses whitespace. `names_match()` then compares with and without spaces, accepts a substring, accepts a token-subset match, and tolerates **one differing character** in a token (but only if at least two other tokens match exactly, so "زهرا مجاهدی" never matches "زهرا نیلی"). | Letters the code does **not** unify — `ة`/`ه`, `ؤ`/`و`, `آ`/`ا`, or a Persian/Arabic `ه` with a different form — will still fail. Add them to the replacement chain in `normalize_counselor_name()`. |
| The age range of a counselor is ignored | `parse_age_bounds_perfect()` understands Persian and Arabic digits, number words, "تا پایان نوجوانی", "محدودیت خاصی ندارد", "بالای …", and `N تا M` / `N الی M` patterns. An unrecognised phrase returns the wide default `(0, 120)`, which matches everyone. | Write the range in a form the parser knows, e.g. `۱۸ الی ۰۰` or `نوجوان`. |
| A user cannot escape a question | Every question offers a **شروع مجدد** button, and `شروع` / `/start` are also accepted as text. | Press the button, or type `شروع`. |
| The GHQ question counter looks wrong | `SUBSCALES` points at **fixed index ranges** of `GHQ_QUESTIONS`. Adding or reordering a question without updating `SUBSCALES` shifts every subscale. | See [Contributing → Adding a GHQ question](Contributing#adding-a-ghq-question-safely). |

---

## Admin operations

| Symptom | Cause | Fix |
|---|---|---|
| The broadcast failed for many recipients | Bale throttles bulk sends. The code already pauses 50 ms per recipient and adds an extra 0.5 s pause every 20 sends; the failure counter also separates **blocked / deactivated** users. | Wait a few minutes and retry. Broadcast to a smaller, more relevant audience. People who blocked the bot can never be reached. |
| The broadcast sends but nobody sees it | `copy_message()` sends the message to each id from `SELECT DISTINCT first_telegram_id FROM users` — **only users who have talked to the bot** are in that table. | New, unregistered users are not in the list. That is by design, not a bug. |
| The broadcast sends the wrong thing | The candidate is whatever you sent or replied to. Replying to any message outside the intake form makes that message the broadcast candidate. | Use `/cancel_broadcast`, then start over. |
| `/export` produces a file with two identical-looking sheets | By design: sheet 1 is sorted by name and visit number, sheet 2 by recency. The columns are the same. | Sort in Excel if you want a different order. |
| `/feedback` says the counselor was not found | The name is fuzzy-matched against the **active roster**. If the roster was replaced and the name is gone, the feedback is not recorded. | Check the exact name in the current roster and re-send. |
| `/feedback` says the concept number is invalid | The numbers are the fixed `FEEDBACK_CONCEPTS` list (1 = اضطراب … 11 = پزشکی_روانپزشکی). | Use a number from the table in [Admin Panel](Admin-Panel#feedback--training-the-engine). |
| `/learning` is empty | Nothing has been recorded yet. | Send a `/feedback` first. |
| The Excel export arrives but the file will not open | The workbook is generated in memory with `openpyxl`; a truncated file means the process was killed during generation. | Re-run `/export`. |

---

## Where to look when nothing above fits

| Artefact | What it tells you |
|---|---|
| `python main.py` console output | The bot logs with `logging.basicConfig(level=logging.INFO)`: crawler attempts, "🤖 AI counseling bot started with 2h crawler interval", and every unhandled error via `_global_error_handler`. |
| The Excel export | The full intake history, the GHQ scores, and the recommendations that were actually given. |
| `user_records.db` | `users`, `user_requests`, `consultants`, `upload_history`. Open it with any SQLite client. |
| `ai_knowledge.db` | The `concept_feedback` learning table — every positive and negative signal. |
| `appointments.db` | The raw crawl output: one row per slot, plus per-counselor status rows. |
| `references/site-structure-reference.html` | The saved copy of the team page the crawler was written against — the reference for a markup change. |

---

## See also

* [Setup and Deployment](Setup-and-Deployment) — the first-run checklist.
* [Admin Panel](Admin-Panel) — what every admin command does.
* [Architecture](Architecture) — which component owns which failure.
* [Contributing](Contributing) — the conventions to follow when fixing a bug.
