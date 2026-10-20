# GHQ-28 Screening

The bot offers every visitor a 28-question wellbeing screen before it makes a recommendation.
This page explains what the instrument measures, exactly how the code asks and scores it, how the
result influences the ranking, and where the ethical line sits.

---

## What GHQ-28 is

GHQ-28 (General Health Questionnaire, 28-item version) is a widely used **screening** instrument
for non-specific psychological distress. It is *not* a diagnostic instrument: it does not name a
disorder, and it is not administered or interpreted by a clinician here. Its value in this project
is that it converts a vague self-description ("I feel stressed") into **four numbers** that the
matching engine can use to route the user toward counselors with the right focus.

The implementation lives entirely in `ghq_analyzer.py` — 28 questions, 4 subscales, three
functions, no dependencies.

| | |
|---|---|
| **Items** | 28, each answered on a 4-point scale (`0`–`3`) |
| **Subscales** | 4 × 7 items |
| **Maximum total** | 84 (28 × 3) |
| **Time to complete** | 28 one-tap replies in a chat window |
| **Storage** | The score dict is written to `user_records.db` as JSON in the `user_requests` row |

---

## The four subscales

`SUBSCALES` maps each subscale to a **contiguous slice** of the question list — which is why the
question order in `GHQ_QUESTIONS` must not be shuffled without also changing `SUBSCALES`:

| Subscale key | Question indices | Maximum | What it covers |
|---|---|---|---|
| `somatic` | 0–6 | 21 | Physical health, energy, pain, headaches, sleep quality, feeling unwell |
| `anxiety` | 7–13 | 21 | Worry, restlessness, panic-like fear, tension, difficulty managing demands |
| `social` | 14–20 | 21 | Concentration, work performance, feeling effective and able to cope |
| `depression` | 21–27 | 21 | Hopelessness, worthlessness, loss of pleasure, and the three self-harm / suicidal-ideation items |

The user-facing message labels them as:

* `somatic` → **علائم جسمانی** (physical symptoms)
* `anxiety` → **اضطراب و اختلال خواب** (anxiety and sleep disturbance)
* `social` → **اختلال عملکرد اجتماعی** (social dysfunction)
* `depression` → **افسردگی شدید** (severe depression)

---

## How the questions are asked

The conversation reaches the `ASK_GHQ` state right after the branch question, and the bot says:

> 📋 **آزمون غربالگری سلامت عمومی (GHQ-28)**
> تکمیل این آزمون اختیاری است اما به سیستم کمک می‌کند شرایط شما را با دقت بالینی بسیار بالاتری تحلیل کند.
> آیا مایل هستید این تست کوتاه (۲۸ سؤال) را پاسخ دهید؟

with a **بله / خیر** keyboard.

* **"بله"** → the bot walks through all 28 questions, one per message.
* **"خیر"** → the screening is skipped and the flow goes straight to matching. The result is
  identical to a zero screen for the ranking: `ghq_scores` stays `None`, so the engine's
  `ghq_active` flag is `False` and no GHQ boost applies.

Each question is rendered as:

```
📝 سؤال 12 از ۲۸:

آیا بدون دلیل مشخص دچار ترس یا وحشت شده اید؟

👇 لطفاً یکی از گزینه‌های زیر را انتخاب فرمایید:
[0 - به هیچ وجه] [1 - نه بیش از معمول] [2 - بیش از معمول] [3 - بسیار بیشتر از معمول]
```

The reply keyboard is rebuilt for every question (`ReplyKeyboardMarkup(kb, resize_keyboard=True)`),
with a **شروع مجدد** (restart) button appended so the user can bail out at any point.

### Answer parsing

`_parse_ghq_choice(text, opts)` in `main.py` is deliberately forgiving, because users type rather
than tap:

1. Persian digits (`۰۱۲۳۴۵۶۷۸۹`) are translated to ASCII.
2. A **leading number** wins if it is a valid option index (`^(\d+)`).
3. Otherwise the code looks for an **option label inside the text** (or the text inside an option).
4. Otherwise **any number** in the text is tried as an index.
5. If nothing matches, the bot replies with a warning and **re-asks the same question**.

The stored value is the **0-based option index**, not the label — so the database holds small
integers and the scorer is a plain sum.

### The question bank

<details>
<summary>All 28 questions as they appear in <code>GHQ_QUESTIONS</code> (click to expand)</summary>

| # | Subscale | Question (Persian) | Answer options |
|---|---|---|---|
| 1 | somatic | آیا احساس کرده اید که از نظر جسمی کاملا سالم و سرحال هستید؟ | بیش از معمول / در حد معمول / بدتر از معمول / بسیار بدتر از معمول |
| 2 | somatic | آیا احساس کرده اید که به یک داروی تقویتی احتیاج دارید؟ | به هیچ وجه / نه بیش از معمول / بیش از معمول / بسیار بیشتر از معمول |
| 3 | somatic | آیا به تازگی حس کرده اید که توان و انرژی بدنی تان تحلیل رفته است؟ | به هیچ وجه / نه بیش از معمول / بیش از معمول / بسیار بیشتر از معمول |
| 4 | somatic | آیا در هفته های اخیر حس کرده اید که بیمار یا ناخوش هستید؟ | به هیچ وجه / نه بیش از معمول / بیش از معمول / بسیار بیشتر از معمول |
| 5 | somatic | آیا در هفته های اخیر سردرد داشته اید؟ | به هیچ وجه / نه بیش از معمول / بیش از معمول / بسیار بیشتر از معمول |
| 6 | somatic | آیا اخیرا در سر خود احساس سنگینی یا فشار داشته اید؟ | به هیچ وجه / نه بیش از معمول / بیش از معمول / بسیار بیشتر از معمول |
| 7 | somatic | آیا اخیرا دچار احساس سرمای شدید یا گُرگرفتگی شده اید؟ | به هیچ وجه / نه بیش از معمول / بیش از معمول / بسیار بیشتر از معمول |
| 8 | anxiety | آیا در اثر نگرانی یا دل مشغولی زیاد، خواب تان کم شده است؟ | به هیچ وجه / نه بیش از معمول / بیش از معمول / بسیار بیشتر از معمول |
| 9 | anxiety | آیا اغلب شب ها چند بار از خواب بیدار شده اید؟ | به هیچ وجه / نه بیش از معمول / بیش از معمول / بسیار بیشتر از معمول |
| 10 | anxiety | آیا در هفته های اخیر به طور مداوم دچار خستگی شده اید؟ | به هیچ وجه / نه بیش از معمول / بیش از معمول / بسیار بیشتر از معمول |
| 11 | anxiety | آیا در هفته های اخیر بدخلق یا زودرنج شده اید؟ | به هیچ وجه / نه بیش از معمول / بیش از معمول / بسیار بیشتر از معمول |
| 12 | anxiety | آیا بدون دلیل مشخص دچار ترس یا وحشت شده اید؟ | به هیچ وجه / نه بیش از معمول / بیش از معمول / بسیار بیشتر از معمول |
| 13 | anxiety | آیا در هفته های اخیر حس کرده اید که نمی توانید شرایط را آن طور که می خواهید مدیریت کنید؟ | به هیچ وجه / نه بیش از معمول / بیش از معمول / بسیار بیشتر از معمول |
| 14 | anxiety | آیا در بیشتر مواقع بیقرار، مضطرب یا ناآرام هستید؟ | به هیچ وجه / نه بیش از معمول / بیش از معمول / بسیار بیشتر از معمول |
| 15 | social | آیا سعی کرده اید که با کار یا فعالیت های مختلف، خود را مشغول نگه دارید؟ | بیش از معمول / در حد معمول / کمتر از معمول / بسیار کمتر از معمول |
| 16 | social | آیا احساس کرده اید که برای انجام کارهای روزمره، وقت زیادی را مصرف می کنید؟ | کمتر از معمول / در حد معمول / بیش از معمول / بسیار بیشتر از معمول |
| 17 | social | آیا در مجموع از عملکرد خود، در کارها راضی و خشنود هستید؟ | بهتر از معمول / تقریبا در حد معمول / بدتر از معمول / بسیار بدتر از معمول |
| 18 | social | آیا از شیوه ای که برای انجام وظایف خود به کار برده اید راضی هستید؟ | بیش از معمول / تقریبا در حد معمول / کمتر از معمول / بسیار کمتر از معمول |
| 19 | social | آیا احساس می کنید که در انجام کارها، نقش موثری دارید؟ | بیش از معمول / در حد معمول / کمتر از معمول / بسیار کمتر از معمول |
| 20 | social | آیا احساس می کنید در تصمیم گیری های خود توانمند هستید؟ | بیش از معمول / در حد معمول / کمتر از معمول / بسیار کمتر از معمول |
| 21 | social | آیا می توانید از انجام فعالیت های روزمره خود لذت ببرید؟ | بیش از معمول / در حد معمول / کمتر از معمول / بسیار کمتر از معمول |
| 22 | depression | آیا در هفته های اخیر به این فکر کرده اید که ارزش چندانی ندارید؟ | به هیچ وجه / نه بیش از معمول / بیش از معمول / بسیار بیشتر از معمول |
| 23 | depression | آیا در هفته های گذشته این حس را داشته اید که هیچ امیدی در زندگی ندارید؟ | به هیچ وجه / نه بیش از معمول / بیش از معمول / بسیار بیشتر از معمول |
| 24 | depression | آیا احساس می کنید زندگی ارزش ادامه دادن را ندارد؟ | به هیچ وجه / نه بیش از معمول / بیش از معمول / بسیار بیشتر از معمول |
| 25 | depression | آیا به روش هایی فکر کرده اید که بتوانید به خود آسیب رسانید؟ | هرگز / چنین فکر نمی کنم / به ذهنم خطور کرده است / قطعا چنین است |
| 26 | depression | آیا بارها فکر کرده اید که به علت ناراحتی عصبی نمی توانید هیچ کاری را انجام دهید؟ | به هیچ وجه / نه بیش از معمول / بیش از معمول / بسیار بیشتر از معمول |
| 27 | depression | آیا احساس کرده اید که ای کاش دیگر در این دنیا نباشید، تا از همه رنج ها رها شوید؟ | به هیچ وجه / نه بیش از معمول / بیش از معمول / بسیار بیشتر از معمول |
| 28 | depression | آیا تا به حال درباره پایان دادن به زندگی خود فکر کرده اید؟ | هرگز / چنین فکر نمی کنم / گاهی به ذهنم می آید / قطعا چنین است |

</details>

> **Note on item 25.** The self-harm item is scored on a *different* scale from the rest: the
> options run from **"هرگز" (never, = 0)** to **"قطعا چنین است" (definitely, = 3)**. That is
> intentional — the polarity of the item matches the others ("more = worse"), so it can be summed
> with the rest of the subscale without special-casing.

---

## How the score is computed

```python
def calculate_ghq_scores(answers):
    scores = {}
    for key, indices in SUBSCALES.items():
        scores[key] = sum(answers[i] for i in indices)
    scores['total'] = sum(answers)
    return scores
```

That is the whole scorer. Because each answer is already a 0–3 index, the subscale sums are
**0–21** and the total is **0–84**.

The result dict has exactly five keys:

```python
{'somatic': 5, 'anxiety': 9, 'social': 6, 'depression': 12, 'total': 32}
```

It is stored in `user_data_cache[uid]["ghq_scores"]`, passed to the engine as
`user_info["ghq_scores"]`, and persisted to `user_records.db` in the `ghq_scores` column as JSON
(the `ghq_total` column holds the total separately, for fast filtering in Excel exports).

---

## How the score is interpreted

### Per subscale — `interpret_score(score)`

| Score | Label | Meaning in the user-facing output |
|---|---|---|
| `≤ 9` | **سالم** (healthy) | no elevated distress on this subscale |
| `10 – 15` | **متوسط** (moderate) | some elevated distress |
| `≥ 16` | **شدید** (severe) | high distress on this subscale |

(The thresholds are shared by all four subscales, and each subscale's maximum is 21.)

### Overall — `get_ghq_message(scores)`

| Condition | Message shown to the user |
|---|---|
| `total ≥ 43` **or** `depression ≥ 15` | ⚠️ *"وضعیت سلامت روان شما نیازمند توجه تخصصی است. پیشنهاد می‌کنیم در اسرع وقت نوبت مشاوره خود را ثبت فرمایید."* |
| `total ≥ 22` (and not the above) | ⚡ *"سلامت روان شما در برخی حوزه‌ها در معرض آسیب است. مشاوره می‌تواند کمک کننده باشد."* |
| otherwise | ✅ *"وضعیت سلامت عمومی شما مطلوب است."* |

The message also lists each subscale with its own band, e.g.:

```
📊 نتایج تست سلامت عمومی شما:
- علائم جسمانی: 5 (سالم)
- اضطراب و اختلال خواب: 9 (سالم)
- اختلال عملکرد اجتماعی: 6 (سالم)
- افسردگی شدید: 12 (متوسط)
- نمره کلی: 32

⚡ سلامت روان شما در برخی حوزه‌ها در معرض آسیب است. مشاوره می‌تواند کمک کننده باشد.
```

### Admin view — a different banding

The Excel export uses a **separate, stricter** banding in `admin_tools._ghq_status()`:

| Total | Column value |
|---|---|
| `None` (the user skipped the screen) | `انجام نداده` |
| `≥ 43` | `شدید` |
| `≥ 24` | `متوسط` |
| `< 24` | `طبیعی` |

Note the difference from the user-facing threshold: the admin view has **no** "متوسط" band between
0 and 23 — anything under 24 is simply `طبیعی` — and it adds an explicit "did not take it" label.
Both bandings are intentional and serve different audiences; if you change one, change the
documentation of both.

---

## How the score feeds the ranking

The engine only uses GHQ when the score dict contains a `total` key:

```python
ghq_active = bool(ghq and isinstance(ghq, dict) and "total" in ghq)
depression = ghq.get("depression", 0) if ghq_active else 0
anxiety    = ghq.get("anxiety", 0) if ghq_active else 0
total_ghq  = ghq.get("total", 0) if ghq_active else 0
is_high_risk = ghq_active and (total_ghq >= 43 or depression >= 15)
```

Four boosts follow from it:

| Boost | Condition | Points |
|---|---|---|
| Psychiatry routing | `is_high_risk` and the profile mentions `روان پزشکان` / `اعصاب و روان` | **+25** |
| Clinical routing | `is_high_risk` and the profile mentions `بالینی` / `رواندرمانگر` | **+15** |
| Depression severity | `depression ≥ 12` and the profile mentions `افسردگی` / `خلق` | **+1.5 × depression** |
| Anxiety severity | `anxiety ≥ 12` and the profile mentions `اضطراب` / `وسواس` | **+1.5 × anxiety** |

Two consequences worth being explicit about:

* **Skipping the screen costs nothing structurally.** Without a score, no GHQ boost applies, and
  the ranking is decided by topic, concepts, ability and availability alone. The screen *refines*
  the ranking; it does not gate it.
* **The severity boosts are the largest non-concept terms.** A user with a depression subscale of
  18 gets `+27` points toward depression-capable counselors — enough to outrank a slightly better
  keyword match, but far short of the `+80` a legal or psychiatry concept carries.

The total score also selects the `ghq_level` recorded with each learning event
(`"severe"` when `total ≥ 43`, otherwise `"normal"`), so the learning table keeps a record of the
severity context in which a counselor was recommended.

---

## Worked example

A user answers the 28 questions with:

```python
answers = [0,1,0,2,1,0,1,   2,1,2,1,0,1,2,   1,1,0,1,1,2,0,   2,1,1,2,1,3,2]
#          └ somatic ─┘     └── anxiety ──┘    └── social ──┘    └── depression ──┘
```

**Step 1 — subscale sums** (7 items each):

| Subscale | Indices | Values | Sum |
|---|---|---|---|
| `somatic` | 0–6 | 0,1,0,2,1,0,1 | **5** |
| `anxiety` | 7–13 | 2,1,2,1,0,1,2 | **9** |
| `social` | 14–20 | 1,1,0,1,1,2,0 | **6** |
| `depression` | 21–27 | 2,1,1,2,1,3,2 | **12** |

**Step 2 — total:** `5 + 9 + 6 + 12 = 32`.

**Step 3 — interpretation:**

| Subscale | Score | Band |
|---|---|---|
| somatic | 5 | سالم |
| anxiety | 9 | سالم |
| social | 6 | سالم |
| depression | 12 | متوسط |

**Step 4 — overall message:** `total = 32 < 43`, and `depression = 12 < 15` → the **⚡ moderate**
message: *"سلامت روان شما در برخی حوزه‌ها در معرض آسیب است. مشاوره می‌تواند کمک کننده باشد."*

**Step 5 — effect on ranking:** `is_high_risk` is **False** (32 < 43 and 12 < 15), so no
psychiatry-routing boost fires. But `depression = 12 ≥ 12`, so every candidate whose profile
mentions `افسردگی` or `خلق` receives `+12 × 1.5 = +18` points.

**Step 6 — admin view:** `_ghq_status(32)` → `متوسط` (since 24 ≤ 32 < 43).

**Step 7 — storage:** the dict `{'somatic': 5, 'anxiety': 9, 'social': 6, 'depression': 12,
'total': 32}` is written to `user_requests.ghq_scores` as JSON, and `32` to `ghq_total`.

---

## Boundaries and ethics

> [!CAUTION]
> **A screening score is a signal, not a diagnosis.** Everything below is a hard rule for anyone
> modifying this project.

**What the score must never be used for**

* It is **not** a diagnosis, and no output of this module states one. `interpret_score()` returns
  only band labels (`سالم` / `متوسط` / `شدید`) — severity, not disorder.
* It is **not** a triage gate. The screen is skippable by design, and skipping it changes the
  ranking only by removing boosts — it never blocks the user from receiving recommendations.
* It is **not** a crisis-detection mechanism. A user answering 3 on the self-harm item gets a
  generic "needs specialist attention" message from `get_ghq_message()` and a psychiatry-capable
  counselor ranked higher — nothing more. If this project ever needs real crisis handling, it
  needs a separate, explicit protocol; the current code does not provide one and should not be
  mistaken for one.

**Data handling**

* Answers are sensitive health-adjacent data and are stored **locally** in `user_records.db`.
  Nothing is sent to a third party: the only outbound traffic is the Bale API and the crawler's
  read of the center's own public site.
* The `.gitignore` excludes `*.db`, so the screening results cannot be committed by accident.
  Still treat the database as a backup-worthy, access-restricted artifact.

**Fairness and clinical responsibility**

* The GHQ boosts deliberately push toward *more specialised* counselors; they never suppress a
  counselor for being insufficiently specialised. Hard filters (gender, branch, age) are a
  different matter — those are explicit user constraints and are applied first.
* The final decision is the user's: the bot returns two options with reasons and a booking link,
  and the clinic's own intake remains authoritative.
* When you change thresholds, change them **in both** `ghq_analyzer.get_ghq_message()` and
  `admin_tools._ghq_status()`, and update this page. A threshold that only exists in one place is
  a threshold nobody can reason about.

---

## See also

* [Matching Engine](Matching-Engine) — the full scoring table, including the GHQ terms.
* [Admin Panel](Admin-Panel) — where the GHQ columns appear in the Excel export.
* [Contributing](Contributing) — how to add a question without breaking the subscale indices.
