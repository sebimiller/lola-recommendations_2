# Data notes – Group Recommendations 2 (Client: LOLA)

RDMAI · WU Vienna · WS 2026/27
Status: **intermediate presentation, 16 Dec 2026**. Planned steps are marked as *planned*; open points as **TODO**.

---

## 1. Purpose of the data

We test whether a list of 5 items picked by an AI agent from three onboarding answers gets higher **relevance** and **rent-intention** ratings than a simple, no-AI benchmark: the 5 most-rented LOLA items in the student's chosen category and budget.

The benchmark list is **our own construction**, not an existing LOLA app feature. It represents the simple filter LOLA could build without AI.

---

## 2. Data sources

| Source | What | Status |
|---|---|---|
| LOLA catalogue export | All listings with category, price, availability, rentals/views | **TODO:** request the export from LOLA (not yet requested) |
| Mock catalogue (Plan B) | 30 invented items in the same columns, clearly labelled as invented | Used to build and test scripts until the real export arrives |
| KoboToolbox survey | Participant answers and ratings | *Planned:* pilot with 5 students early Jan, then fielding |

---

## 3. Pipeline

```
data/raw/catalogue.csv          LOLA export, raw, never edited
        ↓  R cleaning script + codebook
data/clean/catalogue_clean.csv  rental listings only, columns documented
        ↓  AI agent (List A) + R filter (List B), checked by check.R
outputs/profile_lists.csv       60 profiles × (5 AI items + 5 benchmark items)
        ↓  attached to the KoboToolbox form as a media file (pulldata())
KoboToolbox survey              EU server
        ↓  API download into R
analysis (paired t-test)        only aggregated results go to outputs/
```

Rules:
- `data/raw/` is read-only. Nobody (human or agent) edits it.
- The agent may only write to `R/` and `outputs/`.
- Every agent run gets one line in `LOG.md` (date, brief version, checks passed, reviewed by).

---

## 4. Catalogue fields we need from LOLA

| Field | Use |
|---|---|
| `item_id` | Links lists, survey and analysis |
| `transaction_type` | Keep rental listings only |
| `category` | Matches answer to question 3 |
| `price_per_day` | Matches budget answer (question 2) |
| `available` | Excludes unavailable items |
| `rentals` / `views` | Defines the benchmark list (most-rented; views if too few rentals) |

Our 4 categories (Photo & Video, Event-Tech, Instruments, Sports) follow LOLA's own category names.

---

## 5. Answer profiles

Three single-choice onboarding questions:

| Question | Options | Maps to |
|---|---|---|
| Q1 Purpose | one-off event · trip/holiday · uni/work project · new hobby · regular use | item level, rental length |
| Q2 Budget per day | under €15 · €15–40 · over €40 | `price_per_day` |
| Q3 Category | Photo & Video · Event-Tech · Instruments · Sports | `category` |

5 × 3 × 4 = **60 profiles** (`profiles.csv`). For each profile:
- **List A**: 5 items picked by the AI agent from `catalogue_clean.csv`
- **List B**: 5 most-rented items in that category and budget (R filter, no AI)

Open for discussion: allowing multiple categories (would give 225 profiles).

---

## 6. Quality checks (`check.R`)

The script stops unless:
- every `item_id` exists in the catalogue (no invented items or prices)
- each list has 5 different items
- every price fits the budget answer
- every item is in the chosen category

The overlap between List A and List B is printed, not hidden. In addition, 20 of the 60 lists are reviewed by hand.

---

## 7. Survey data (planned variables)

| Variable | Description |
|---|---|
| `consent` | Informed consent (asked first) |
| `screening` | WU student and no previous LOLA rental |
| `q1_purpose`, `q2_budget`, `q3_category` | Onboarding answers |
| `profile_id` | Hidden field built from the three answers |
| `order_ai_first` | Random order, drawn once (`once(random()) < 0.5`), saved |
| `relevance_A`, `intent_A` | Ratings of the AI list (1–7) |
| `relevance_B`, `intent_B` | Ratings of the benchmark list (1–7) |
| `attention_check` | Pass/fail |
| `duration` | Survey time |
| `experience` | Experience with the gear (beginner … semi-professional), for the exploratory test |
| `age_group` | Age in groups, not years |

Lists are shown only as "List 1" and "List 2" (no "AI" label).
**TODO:** finalise variable names once the KoboToolbox form is built.

---

## 8. Exclusion rules (fixed before data collection)

- Previous LOLA renters (screening)
- Failed attention check
- Completion time under 2 minutes

Target sample: about 90 WU students (paired t-test, d = 0.3, 80% power, α = 0.05).

---

## 9. Data protection

- Consent first: who we are, purpose, duration, anonymous, can stop any time, voluntary, no grade attached.
- Minimal data: no names, no e-mail, no free text; age in groups.
- Storage: KoboToolbox EU server. **Raw survey answers are not committed to Git**; only aggregates go to `outputs/`.
- AI Act: product recommendations and surveys are minimal risk. No chatbot interacts with participants; the AI only builds lists before the survey.
- Legal basis: GDPR (Reg. (EU) 2016/679), AI Act (Reg. (EU) 2024/1689).

---

## 10. Open points

- [ ] Request the catalogue export from LOLA (fields in section 4)
- [ ] Replace the mock catalogue with the real export
- [ ] Build and check all 60 lists, review 20 by hand
- [ ] Build the KoboToolbox form, pilot with 5 students
- [ ] Decide: single vs. multiple categories; WU only vs. all Vienna universities (feedback from intermediate presentation)
