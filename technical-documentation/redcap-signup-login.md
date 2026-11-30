# REDCap signup / login

Plain-language rules for how **REDCap** registration fields relate to
**spotsymptoms.org** (website) accounts.

Always say **REDCap** or **website / spotsymptoms.org** so it is clear which
system you mean. They are different and do not always line up 1:1.

**Staff flowchart:** [Login decision chart](https://tutorial.spotsymptoms.org/docs/login-decision.html)
(on the SPOTS Tutorial site — family setup practice is separate from these guides).

## Two systems

| System | What it holds | Who needs one |
|---|---|---|
| **REDCap** | Every parent and every child has a record, a **Username** (`spots_user_id`), and a **Primary email** (`email_primary`) | Always — study registration |
| **Website (Cognito)** | The spotsymptoms.org sign-in account (password or Google) | Shared login: **parent only**. Own-login child: **child also** signs up |

After website sign-in, login looks up the Cognito email in REDCap where
**Username = that email** OR **Primary email = that email**.

## Shared login (default / most families)

- Parent signs up once on spotsymptoms.org.
- Child does **not** create a website account.
- Both report from the parent’s login (Reporting as picker, then header switcher).
- In REDCap, parent and child still get **different** Usernames (e.g. `smith_parent` / `smith_child`).
- Primary email on **both** rows = parent’s email (use the Google-linked address if the parent signs in with Google).

## Child own login (exception)

- Child’s REDCap **Username** = child’s email (lowercase).
- Child’s REDCap **Primary email** = still the **parent’s** email (study alerts, gift cards, interview).
- On spotsymptoms.org signup, child enters that **same** child email in Username and again in Email.
- Login matches the child on Username only → goes straight in (no picker).
- Parent signs in with the parent email → goes in **as parent** (no Reporting as button for this child-own kid). Parent can still report **for** the child via the header Child picker.

If REDCap Username is `smith_child` but the website account uses the child’s email, sign-in will not find the REDCap row.

### Shared device / Google vs password (child-own)

- On a shared computer or tablet: **Logout** first, then **Sign in with Google** so the Google account chooser can appear.
- Child-own kids can sign in with **email + password** or **Sign in with Google** (when the Google email matches their SPOTS login email).
- On a shared device, each person should pick **their own** Google account.

## Approved REDCap field notes (study registration)

### Username (`spots_user_id`)

- **Parent:** Letters, numbers, `_` or `-`
- **Child who will login under parent’s account:** Letters, numbers, `_` or `-`
- **Child who will login by themselves:** Child’s email address (lowercase)

A parent *can* put their email in REDCap Username; the site will still find them.
Preferred practice is still letters / numbers / `_` / `-` so each person has a
unique Username, and email-as-Username stays reserved for own-login children.

### Primary email (`email_primary`)

- Parent’s email address
- For children, enter the same email used for the parent
- **IMPORTANT:** If the parent will log in with Google, enter the email linked to their Google account
- Used for symptom alerts, final interview, gift cards, and study documents

## Password reset myth (common mix-up)

**Wrong:** “Anyone whose Username is an email must have staff manually reset their password, unless they register with a different Email on the website.”

**Right:**

1. If REDCap Username is an email, spotsymptoms.org signup **requires** the same address in the Email box. A different email is blocked.
2. Manual reset is for people who use **email MFA** (sign-in codes by email). Those accounts cannot use Forgot Password; staff use **Admin Dashboard → Reset user password**.
3. Authenticator-app MFA can usually use Forgot Password as normal.
4. Google sign-in has no Cognito password — do not use temp-password reset for those accounts.

## Technical notes

**Private staff/agent source (same topic):** `docs/auth/redcap-signup-login-staff-guide.md`  
**Related private docs:** `docs/auth/parent-child-email-login-scenarios.md`, `docs/signup/README.md`, `docs/cognito/admin-temporary-password-reset.md`, `docs/cognito/mfa-required-totp.md`  
**Cursor rule:** `.cursor/rules/auth-cognito-username.mdc`

Reporting as / Switch user is only for **shared** Cognito login. Child-own rows are dropped from the shared-login picker (`shared_login_picker_records`). Parent still reports for them via `/family` Child picker.

