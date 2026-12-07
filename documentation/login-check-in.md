# Login Check-In

Short, required modal on **Home** after sign-in. Two questions on the signed-in
person’s login row:

1. `feeling_overall` — How are you / is your child feeling since last login?
2. `problems_toggle` — Do you / does your child have problems to tell us about?

This is **not** the [Symptom Monitoring Survey](./symptom-monitoring-survey.md)
(the longer CTCAE survey).

**Open product decisions** (shared with the long survey): fill out
[SPOTS — Long survey & Login Check-In rules](https://forms.gle/iZnXyMLLXUHf7ZQB9)
so we can lock first-login vs later rules before changing the app.

![Login Check-In](../assets/screenshots/login-check-in.png)

## How it works

- **When:** Skips the **first-ever** login (fewer than two login rows for that
  person). From the second login onward: once per study day (America/Chicago).
  Resets at midnight Central.
- **Where:** Home modal (after the long survey when that was due).
- **Required:** Yes — no dismiss / overlay close / Escape.
- **Who:** Child and parent sessions (admin skips).
- **Write target:** The **session** user’s existing login row — even when a
  parent has a child selected for symptoms/survey. Parent check-in never creates
  a child login row.
- **Parent copy:** “Your child” wording (generic — not tied to which child is
  selected).
- **Thank-you:** No (thank-you is long-survey only).

## Quick matrix

| Login / session | Login row created for | Login Check-In? | Answers saved on |
|-----------------|----------------------|-----------------|------------------|
| Child alone | Child | Yes | Child login |
| Parent alone | Parent | Yes (parent copy) | Parent login |
| Shared → report as child | Child | Yes | Child login |
| Shared → report as parent | Parent | Yes (parent copy) | Parent login |
| Parent + child picker | Parent only | Yes (parent copy) | Parent login — not a new child login |

## Versus the long survey

| | Login Check-In | Symptom Monitoring Survey |
|---|----------------|---------------------------|
| Length | 2 questions | Full enrolled symptom list |
| First login | **Skipped** | Can show if due |
| Later | Once per Chicago day | Every N weeks after `survey_last_completed` |
| About | Session user (parent copy asks about “your child”) | Always the study child |

If someone says they did not get “the survey” on first login, ask which one they
mean — check-in is designed to skip the first login; the long survey uses
different REDCap fields (see [Symptom Monitoring Survey](./symptom-monitoring-survey.md)).

