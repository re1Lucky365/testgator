# Writing test questions non-technical testers can answer

A TestGator question is only as good as a tester's ability to act on it without asking you what it means. If you
find yourself wanting to explain a question, rewrite the question instead. Below are worked rewrites — read a few
before writing your first plan.

## The core moves

1. **Strip the implementation language.** A tester doesn't know what a "session", a "modal", a "toast", or an
   "endpoint" is — describe the screen, the button, the message, in the words a first-time user would use.
2. **Split compound questions.** The moment a question has an "and" joining two different actions or two different
   checks, it's two questions. A tester who hits a problem on the second half can't tell you which half broke.
3. **Lead with the action, end with the expected result.** "Do X. You should see Y." Testers shouldn't have to
   infer what success looks like.
4. **Name the exact label on screen.** "Tap the button" is ambiguous if there are three buttons. "Tap 'Create
   account'" isn't.
5. **Keep setup context to one short sentence, only if it's actually needed.** Don't explain why the feature
   exists — just what the tester needs to already have (an account, a specific item in their cart, etc.) before
   starting.

## Before / after

**Bad:** "Verify the OTP auth flow completes and the JWT is persisted correctly across a session refresh."

**Good (split in two):**
- "Enter your email on the login screen. Within a minute you should receive a 6-digit code by email."
- "Enter that code on the app. You should land on your dashboard, not be sent back to the login screen."

---

**Bad:** "Test that the profile update endpoint handles validation errors gracefully."

**Good:** "On your profile page, clear the 'Email' field completely and tap 'Save'. You should see a message
telling you the email is required — the page should not just look broken or blank."

---

**Bad:** "Check checkout flow: cart persistence, payment modal, and order confirmation email."

**Good (split in three):**
- "Add an item to your cart, then close the app completely and reopen it. The item should still be in your cart."
- "Go to checkout and enter test card 4242 4242 4242 4242. The payment screen should show a success message before
  it closes."
- "After a successful payment, check the email you used. You should receive an order confirmation within a few
  minutes."

---

**Bad:** "Confirm responsive layout doesn't break on mobile viewport for the dashboard component."

**Good:** "Open the dashboard on your phone. All the numbers and charts should fit on the screen without you
needing to scroll sideways."

---

**Bad:** "Regression: ensure the logout race condition from v1.3 doesn't reoccur."

**Good:** "Log in, then immediately tap 'Log out' twice in a row, quickly. You should end up back on the login
screen, not stuck on a blank or frozen page."

## A quick self-check before publishing a plan

Read each question and ask: could someone who has never seen the code answer PASS, PASS (with bug), or FAILED with
confidence, using only what's written? If you'd need to add a caveat or a "well, it depends" to explain the
question out loud, rewrite it until you wouldn't.
