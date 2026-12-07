# Symptom Monitoring Survey

The long in-app survey about the **study child’s** symptoms (PRO/CTCAE items
from REDCap enrollment). Separate from [Login Check-In](./login-check-in.md)
(the short Home modal).

**Open product decisions** (first vs second login, who sees which flow): fill out
[SPOTS — Long survey & Login Check-In rules](https://forms.gle/iZnXyMLLXUHf7ZQB9)
so we can lock the rules before changing the app.

![Symptom Monitoring Survey question screen showing Pain frequency options](../assets/screenshots/symptom-monitoring-survey.png)

## How it works

- **Who:** 
  - About the **study child**. Child signed in → can get the survey.
  - Parent with a child selected (“reporting for”) → can get it for that child.
  - Parent alone (no child selected) → skip.
- **When:** 
  - Right after sign-in (when the survey feature is on). 
  - If due → must finish the survey page before the rest of the app. 
  - If not due → Home.
- **Due:** 
  - From the child’s REDCap survey settings (which symptoms + how often
  in weeks). 
  - First time: never completed and enrollment allows it → due.
  - `survey_enrollment = no` skips that first survey. 
  - Later: due when last completed + frequency weeks has passed (America/Chicago).
- **Leaving mid-survey:** 
  - Answers live only in the browser until Submit.
  - Close the tab or crash → nothing saved to REDCap; survey still due next login.
- **Submit:** 
  - Saves the survey answers, stamps `survey_last_completed` on the
  child, then thank-you → Home.
- **Login Check-In:** 
  - Separate Home modal — see [login-check-in.md](./login-check-in.md).

## REDCap cheat sheet

Open the **study child’s** record (not the parent’s, unless you are only
checking parent demographics). Form: **Symptom Monitoring Survey Settings**
(`survey_symptoms`).

**To see if the app will show the long survey today, look only at these:**

| Field | What it means | App uses it? |
| ----- | ------------- | ------------ |
| `survey_symptom_ids` | Which CTCAE items are on the survey | Yes |
| `survey_frequency` | Weeks between surveys | Yes |
| `survey_last_completed` | **Latest** finish date (or seeded date). Empty = never completed for due logic | Yes — this is the schedule clock |
| `survey_enrollment` | If last completed is empty: yes → show intro survey; no → skip intro | Yes (first survey only) |

**Ignore these when debugging “are they due?” — easy to misread:**

| Field | Why it confuses |
| ----- | --------------- |
| `survey_enrollment_date` | Enrollment calendar only. **Not** used for due-check |
| `survey_symptoms_complete` | REDCap form status (“Complete”). **Not** “they finished the in-app survey” |
| Parent’s `survey_last_completed` | Parent-as-self never gets the long survey. A blank stamp on the parent does not mean the kids owe a survey |

**Quick due math (America/Chicago):**

- Last completed **empty** + enrollment yes/missing + symptoms + frequency set → **due** (intro)
- Last completed **empty** + enrollment **no** → **not due**
- Last completed set → due when today ≥ last completed + `survey_frequency` weeks

**“When did they first finish?”** — there is no first-completed field.
`survey_last_completed` is **latest only**. For history, on that child’s
`reported_symptoms` rows with `symptom_category = survey`, sort by
`symptom_date_time_selected` (include soft-deleted if you cleared them for
testing). Earliest date ≈ first submit. A date with **no** survey answer rows
often means the stamp was **seeded by hand**, not an in-app submit.

**After a parent reports for a child:** the stamp still goes on the **child’s**
`survey_last_completed`. For “are they due?” trust the child’s stamp.

## New child checklist (so the intro survey can show)

On the **child** Symptom Monitoring Survey Settings form:

1. Fill `survey_symptom_ids` and `survey_frequency`
2. Leave `survey_last_completed` **empty**
3. Set `survey_enrollment` to **yes** (or leave blank — blank counts as yes)
4. Have them log in as the child, **or** as parent with that child selected

If last completed is already filled (even to match enrollment date) and there
are no `symptom_category = survey` rows, the app treats them as already done
for this cycle.

## Who gets the survey (matrix)

| Login / session | Survey about | Survey if due? | Login Check-In on Home? |
|-----------------|--------------|----------------|-------------------------|
| Child alone | That child | Yes | Yes |
| Parent, no child selected | — | No → Home | Yes (parent copy) |
| Parent + child selected (“reporting for”) | Selected child | Yes | Yes (parent copy) |
| Shared account → report as child | That child | Yes | Yes |
| Shared account → report as parent, no child selected | — | No → Home | Yes (parent copy) |
| Shared account → report as parent, then select child | Selected child | Yes | Yes (parent copy) |

## Product rules (short)

| Topic | Decision |
| ----- | -------- |
| Name | Symptom Monitoring Survey (CTCAE items only) |
| Where | In-app full-page survey (not email) |
| Who | Study child as self, or parent reporting for that child. Parent-as-self skips. |
| Required | Must finish before Home / rest of app when due |
| Scales | 0–3 (presence Yes/No where used) |
| Schedule clock | Child’s `survey_last_completed` |

