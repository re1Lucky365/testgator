47501Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (jump-ahead state projection,
        immutable SHA-256 hash chains, invariant policy gates, and tiered
        SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3.
# TestGator

Repositories: [testgator_client](https://github.com/arkdevuk/testgator_client) (
frontend) · [testgator_server](https://github.com/arkdevuk/testgator_server) (
backend) · [testgator-cli](https://github.com/arkdevuk/testgator-cli) (agent-facing CLI)

**TestGator helps teams organize software testing to fight back against bugs.**

Built for non-technical testers — no setup, no jargon. Just clear testing plans, simple feedback, and results everyone
can understand. Instead of asking testers to file bug reports through a dev tool, TestGator lets them sign in with
nothing but their email: they enter it, get a one-time code, and land straight in their assigned testing plan. They work
through it step by step, calling each one **PASS / PASS (with bug) / FAILED** with comments, screenshots, and files
where it helps — while TestGator quietly captures browser, OS, screen resolution, and geolocation in the background, so
devs get context instead of "it's broken, trust me."

`Testing plans` · `Releases` · `Feedback` · `Open source`

## Why TestGator

- **Reduce testing chaos** — bring structure to testing so teams can focus on building great software instead of chasing
  testers for status updates.
- **Make feedback simple** — testers share clear, structured feedback with files and context, without learning a dev
  tool.
- **Keep quality visible** — progress stays transparent and collaboration effortless, for testers and developers alike.

## Features

- **Interactive testing plans** — dev teams build structured, step-by-step test plans.
- **Email OTP login for testers** — testers sign in with their email and a one-time code, no password or account setup.
- **Simple feedback** — PASS / PASS (with bug) / FAILED, plus comments and file/screenshot uploads.
- **Automatic environment capture** — browser, OS, screen resolution, geolocation, no manual reporting.
- **Projects & releases** — plans are organized under releases, releases under projects.
- **Role-based tester assignment** — reuse testers across plans or assign fresh ones.
- **Two auth modes for the product/dev team** — local database accounts or LDAP, selectable per deployment (testers
  always use email OTP, separate from this).

## Architecture

TestGator ships as two independently deployed applications:

| Component  | Path               | Stack                                                                |
|------------|--------------------|----------------------------------------------------------------------|
| **Client** | `testgator_client` | React 19 + Vite, served as a static build via Nginx                  |
| **Server** | `testgator_server` | Symfony 7.2 + API Platform 4 (PHP ≥8.4), running on FrankenPHP/Caddy |

The server also expects a PostgreSQL database and, for file uploads, an S3-compatible bucket. Team/dev logins can run
against the server's own internal user database (default) or against an LDAP server — LDAP is optional, not required. A
Mercure hub is bundled into the FrankenPHP image for future realtime updates, but it's currently disabled (commented
out in `docker/frankenphp/Caddyfile`) — nothing publishes or subscribes to it yet.

## Built for AI agents too

TestGator's REST API is the same one an AI coding agent can drive directly — two pieces make that practical instead
of asking an agent to speak raw JSON-LD:

- **[`testgator-cli`](https://github.com/arkdevuk/testgator-cli)** — an agent-facing command-line client. Same
  public API `testgator_client` already uses, no MCP server, no backend changes. It authenticates once, unwraps
  every response down to plain compact JSON, and exposes the project → release → plan → question → tester → answer
  hierarchy as one command per resource (plus composite commands like `plan duplicate` and `test-invite`). Run
  `testgator-cli guide` after installing it for a full, always-current orientation.
- **[`agent/skills/app-testing-manager`](agent/skills/app-testing-manager/SKILL.md)** — a portable skill (in this
  repo) that teaches an agent *how* to use TestGator well: what to test and when, how to phrase questions a
  non-technical tester can actually answer, how to drive `testgator-cli` end to end, and what to do with the
  results — hand it back to the user as a summary, or use it to go fix the bug.

Together they let an agent set up a test plan, invite real testers, and read structured feedback back — the same
loop a human dev team already gets from the web client, just callable from a shell.

## Repository layout

- `testgator_client` — the tester/dev-facing web GUI.
- `testgator_server` — the REST API: projects, releases, plans, feedback, auth, file uploads.
- `testgator-cli` — agent-facing CLI client of the same REST API (separate repository).
- `agent/skills` — portable skills for AI agents working with TestGator (e.g. `app-testing-manager`).

## Local development

Prerequisites: Docker, PostgreSQL (or use the bundled dev DB in the server's `compose.yml`).

```bash
# server
cd testgator_server
cp .env .env.local   # then edit secrets
make up               # docker compose up, dev image with hot reload

# client
cd testgator_client
npm install
npm run dev
```

See each package's own docs for details — this file focuses on shipping the published Docker images.

## License

TestGator is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0-only)** — see [
`testgator_server/LICENSE`](testgator_server/LICENSE) / [`testgator_client/LICENSE`](testgator_client/LICENSE).

In short: you're free to use, modify, and redistribute the code, including running it as a hosted service — but the
AGPL's network clause applies. If you run a modified version and make it available to users over a network, you must
offer those users the corresponding modified source code.

A couple of things the AGPL does **not** grant, per the project's [`NOTICE`](testgator_server/NOTICE) file:

- The **TestGator name, logo, and branding** aren't covered by the license — you can't present a fork or self-hosted
  instance as the official project without arkdevuk's permission.
- "Official" TestGator releases, hosted services, support, and docs come only from arkdevuk or parties they explicitly
  authorize.

If you fork or self-host, keep the LICENSE/NOTICE files intact and identify your instance as independent/unofficial.

---

# Deploying TestGator

Pick a guide based on how you want to run it:

- [`docker-swarm/`](docker-swarm/readme.md) — Docker Swarm cluster
- [`k8s/`](k8s/readme.md) — Kubernetes cluster
- [`docker-single-node/`](docker-single-node/readme.md) — a single server with plain Docker

Each folder has its own step-by-step readme and a ready-to-edit example manifest.
