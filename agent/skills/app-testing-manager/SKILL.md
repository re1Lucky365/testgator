---
name: app-testing-manager
description: Use this skill when the user asks you to test a web or mobile app or feature — after writing or editing code, before a release, on a recurring cadence, or simply on request — by organizing that testing through TestGator (via testgator-cli) instead of writing automated test code. Covers deciding what and when to test, writing test questions plain enough for non-technical human testers, driving testgator-cli end to end, and turning test results into a summary or a bug fix.
---

# App Testing Manager

## Overview

TestGator is a test-management tool built for **human, non-technical testers**: they get a plain-language checklist,
answer PASS / PASS (with bug) / FAILED on each item, and TestGator quietly captures browser/OS/device context in the
background. This skill is about *orchestrating that human testing loop* — deciding what needs a human tester's eyes,
writing questions a non-technical person can answer confidently, driving `testgator-cli` to set it up and enroll
testers, and reading the results back into something useful (a summary for the user, or a bug you go fix).

It is **not** about writing unit/integration test code. If the user wants automated tests, that's a different job —
this skill is specifically the "get real humans to click through the real app and tell me what broke" workflow.

## 1. What is testing, and what should you test

"Testing" here means: hand a real person a small, specific checklist of things to try in the running app, and get
back a structured, honest answer for each — not "looks fine to me" from re-reading your own diff.

**What to test:**

- **A new feature you just built.** Test the feature itself, end to end, from the tester's point of view — not just
  the happy path you had in mind while coding it.
- **Code you edited.** Retest the specific screen/flow whose behavior could have changed. "I only touched styling"
  is not a safe assumption — write the check anyway if there's any doubt.
- **Features indirectly impacted by the change.** Before assuming a change is isolated, think about what shares the
  code you touched: a shared component, a shared API endpoint, shared state/config. If several screens depend on
  what you changed, they each deserve at least one check. When you're not sure how far the blast radius goes, ask
  the user rather than guessing silence into "safe."
- **Recurring/regression issues.** If something was reported broken before and got fixed, add a specific question
  that re-checks exactly that scenario — regressions come back quietly if nothing ever re-asks the question.
- **Cross-environment concerns**, when relevant (a specific browser, OS, or device a bug was tied to). You don't
  need to manually orchestrate this — TestGator captures each tester's browser/OS/device/screen resolution
  automatically, so lean on that data rather than trying to assign testers to devices yourself.

**When to test:**

- Before or right after a release to **production**.
- On a **dev/staging** deploy, to catch things before they reach prod.
- Whenever the **user asks** directly ("test the signup flow", "test what you just built").
- Proactively, right after you finish a non-trivial coding task — *suggest* a test plan rather than silently skipping
  verification, but don't force it on the user if they'd rather move on.
- On a **recurring cadence** for critical flows (login, checkout, whatever this app can't afford to have silently
  break) — a lightweight regression safety net, not just one-off checks after changes.

**How to write questions non-technical people can actually answer:**

- **No tech language.** Never say "endpoint", "payload", "render", "state", "cache", "session" — describe what the
  tester does and sees in plain terms.
- **One action, one check, per question.** If a question secretly checks three things ("log in, update your
  profile, and confirm the email arrives"), split it into three questions. A tester who fails step 2 of a bundled
  question can't tell you which part actually broke.
- **Phrase it as: do this → you should see that.** Concrete steps, concrete expected outcome, in that order.
- **Name exactly what's on screen** — the actual button label or field name the tester will see, not an internal
  name for it.
- **Give only the context that's actually needed** (e.g. "use the email you signed up with"), and keep it short —
  every extra sentence is something a non-technical tester has to parse before they even start the task.
- **Write it so PASS / PASS (with bug) / FAILED is an easy call.** If a tester can't tell whether what they saw
  counts as a bug, the question is still too vague — tighten the expected outcome.

See [`WRITING_QUESTIONS.md`](./WRITING_QUESTIONS.md) in this folder for worked before/after rewrites — genuinely
worth skimming once before writing your first test plan.

## 2. The TestGator paradigm

TestGator organizes everything in one strict hierarchy:

- **Project** — the top-level container for one app/product. Releases and the pool of testers you can draw from
  both belong to a project.
- **Release** — a version of the project under test (e.g. "v1.4.0"). Test plans belong to a release, not directly
  to a project.
- **Test plan** — a named, due-dated set of questions handed to enrolled testers. A plan's state is
  `draft` / `published` / `archived` — testers only ever see plans that are `published`.
- **Question** — one thing to check within a test plan (e.g. "Can you log in?"). A plan's `questionsOrder`
  controls the order testers see them in.
- **Tester** — a person doing the testing: an account with no password, OTP/magic-link login only. You don't create
  testers directly — inviting an email to a plan creates the account automatically if it doesn't exist yet (see
  §3).
- **Answer** — a tester's response to one question on one plan: `state` (`pass` / `pass_with_bugs` / `failed` /
  `blocked` / `pending`) plus a comment, and optionally attachments and captured system info (browser/OS/device).
  Answers are created by testers only — you read and triage them, you never fabricate one.

So a typical flow is: pick (or create) a **project** → pick (or create) a **release** under it → create a **test
plan** under that release → add **questions** to the plan → publish the plan → **invite/enroll testers** on it →
wait for **answers** → read them back.

## 3. Talking to TestGator: testgator-cli

`testgator-cli` is an agent-facing command-line client for TestGator's REST API. It's a pure API client — no MCP
server, no changes to the TestGator backend, nothing to configure server-side. It authenticates once, unwraps the
API's JSON-LD/Hydra noise down to plain JSON, and exposes the project → release → plan → question → tester →
answer hierarchy above as one command per resource.

**Install.** Published on npm as [`testgator-cli`](https://www.npmjs.com/package/testgator-cli) — this is the
normal path:

```bash
npm install -g testgator-cli && testgator-cli --help
```

Building from source is only needed if you're working against an unreleased change (e.g. testing a fix in the
`testgator-cli` repo itself before it's tagged/published):

```bash
git clone https://github.com/arkdevuk/testgator-cli
cd testgator-cli
npm install && npm run build
npm link                       # puts `testgator-cli` on your PATH
# or, without linking: node dist/main.js --help
```

**Point it at a TestGator instance and log in** (once per machine/session — the JWT is cached locally and every
other command reuses it automatically):

```bash
export TESTGATOR_API_URL=https://your-testgator-instance.example.com
testgator-cli login --username <user> --password <pass>
# or, interactively (also caches the API URL for next time): testgator-cli setup
```

**Then, always start with this** — it prints a full, current, agent-oriented orientation (auth, output convention,
every command with a worked example):

```bash
testgator-cli guide
```

Treat `testgator-cli guide` (and each command's own `--help`) as the source of truth for exact flags — commands get
added and flags change, and that output always reflects the build you actually have installed, so don't assume this
skill's examples below are exhaustive.

**The shape of a session**, once logged in:

```bash
# find or confirm the project/release you're working in
testgator-cli project list
testgator-cli release list --project <projectId>

# set up a test plan
testgator-cli plan create --release <releaseId> --name "Login flow" \
  --due-date 2026-08-01T00:00:00+00:00 \
  --content "Use the staging app. Report anything odd, even minor issues."
testgator-cli question create --plan <planId> --name "Can you log in with a valid one-time code?"
testgator-cli question create --plan <planId> --name "Does logging out return you to the homepage?"
testgator-cli plan edit <planId> --state published   # nothing is visible to testers until this

# get testers onto it (creates the tester account automatically if new)
testgator-cli test-invite alice@example.com --plan <planId>
testgator-cli test-invites bob@example.com,carol@example.com --plan <planId>

# later: read results back
testgator-cli answer list --plan <planId> --state failed
testgator-cli answer get <answerId>
```

**Things worth knowing about the CLI's conventions**, since they shape how you should read its output:

- Every command prints one line of compact JSON on success (an array for `list`, an object otherwise) and writes
  `Error: ...` to stderr with a non-zero exit code on failure.
- Every `list` command is paginated (`--page`, `--items-per-page`, defaulting to page 1 / 20 items) and returns a
  plain array with no total count — if you need everything, keep raising `--page` until a call returns fewer than
  `--items-per-page` items.
- `edit` commands only send the fields you pass (PATCH = merge, not full replacement) — you never need to re-supply
  fields you're not changing.
- There is no `answer create` — answers are submitted by testers through TestGator's own client, never by this CLI.

## 4. What to do with test results

First figure out which of these the user actually wants — they're different jobs:

**Just tell me what happened (a summary).** Pull the plan's answers, group them by state, and report back in plain
prose: how many passed cleanly, how many passed with bugs, how many failed or are blocked, and — for anything other
than a clean pass — the tester's comment (and note if there are attachments or captured system info worth opening).
Don't editorialize about severity the user hasn't asked you to judge; just make it easy for them to see where the
problems are.

```bash
testgator-cli answer list --plan <planId>
testgator-cli answer list --plan <planId> --state failed
testgator-cli answer list --plan <planId> --state blocked
```

**Go fix what's broken.** Read the failed/blocked answers' comments (and attachments/system info, when a bug is
environment-specific), trace each one back to the actual code path it's describing, and fix it like you would any
other reported bug. Once you've made a fix, don't just declare it done from reading your own diff — that's the same
trap this skill exists to avoid. Close the loop: either point the user back at the same test plan for a retest, or
create a small follow-up plan/question that specifically re-checks the scenario that failed.

**Triage without losing the signal.** If an answer is a duplicate, invalid, or not actually a bug, mark it rather
than deleting it — deleting throws away the record that someone reported it and why:

```bash
testgator-cli answer edit <answerId> --ignored true     # excluded from stats, but still on record
testgator-cli answer edit <answerId> --important true    # flag as worth prioritizing
```

**If nothing failed**, say so plainly, but don't overclaim — "every enrolled tester who answered reported no
issues" is accurate; "fully verified" or "guaranteed bug-free" isn't. Note if testers were still pending (hadn't
answered yet) rather than silently treating pending as passing.
