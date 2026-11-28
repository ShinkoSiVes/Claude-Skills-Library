---
name: moat
description: Moat, the user's security check for websites and web apps. Load before calling any website or web app finished, before its first deploy, when adding logins, payments, uploads, AI features or a database, and whenever the user says "moat", "security check", "is my site secure", "any vulnerabilities". Only for the user's own projects or ones they are authorized to test.
---

# Moat

A security checklist to run on the user's own web projects. It is a review, not a professional penetration test; say so in the report.

## Rules

- Only the user's own projects, or ones they say they are authorized to test. Never run these against someone else's site.
- The usual ground rules apply: say what will be run and get a yes first.
- Prefer reading code and rules. When a live test is needed, use a request that **should be refused**, on a local or test copy where possible. Never delete or change real data, never create real orders or payments, never flood a service.
- Never print or save secret values. Report that one exists and where.
- Mark each item **Pass**, **Fail**, **Not applicable** (say why) or **Not tested**. Never report a pass that was not checked.

## The 14 attacks

Source: an Instagram reel by the creator "ryannaghib" about vibe-coded apps (https://www.instagram.com/reel/DgEnfQmuViz/, watched 2026-11-28). The wording of the checks is ours.

| # | The attack | What must be true | How to check |
| --- | --- | --- | --- |
| 1 | Typing `/admin` | Admin pages and, above all, admin **data and actions** require a verified identity on the server side. Hiding the link is not protection. | Open admin routes signed out. Call the underlying API or database directly. |
| 2 | Changing the ID in the URL | Every read and write checks that this user may touch this record. | Request another user's record ID. Read the access rules per collection or table. |
| 3 | Finding an API key in the browser | No secret key is in client code or the built bundle. Public keys are protected by rules and restrictions. | Search the build output and network requests for key patterns. |
| 4 | Editing the price | Prices and totals are computed on the server. The client sends only item IDs and quantities. | Read the checkout handler. Send a changed price to a test checkout. |
| 5 | Ordering -1 items | Quantities and amounts are validated server-side: whole, positive, within limits. | Send zero, negative, huge and decimal values. |
| 6 | Faking a payment | An order is marked paid only after the payment provider confirms it (signed webhook or server-side lookup), never because the browser says so. | Read the success-page and webhook code. Confirm the signature is verified. |
| 7 | Redeeming a code 100 times | One-time actions (coupons, rewards, invites) are atomic and recorded. | Read the redeem code for a transaction or unique constraint. |
| 8 | Making yourself admin at signup | The server ignores role, permission and plan fields sent by the client. | Add `role: "admin"` to a test signup or profile update. Check allowed-field lists in rules. |
| 9 | Guessing the login code | Login, one-time codes and password reset are rate-limited, expire, and lock after repeated failures. | Read the auth settings and handlers. |
| 10 | Prompt-injecting the AI | The AI feature treats all user and fetched content as data, holds only the permissions it needs, cannot reach other users' data or secrets, and has usage limits. | Review the system prompt, tools and data it can access. |
| 11 | Putting a script in the username | User text is escaped everywhere it is shown. No raw HTML injection. Links allow only safe schemes. | Search for `innerHTML`, `dangerouslySetInnerHTML`, `eval`. Save a harmless tag as a name on a test copy. |
| 12 | Uploading a file that isn't a photo | Uploads are checked for real type and size on the server or by storage rules, stored outside executable paths, and served safely. | Upload a renamed text file on a test copy. Read the storage rules. |
| 13 | `.env` in Git | No secrets in the repo or its history; `.env*` is ignored. | `git log --all --name-only` for env and key files; search history for key patterns. |
| 14 | Querying the database directly | Queries are parameterized, and the database refuses anything its rules do not allow (no open or test-mode rules). | Search for string-built queries. Try forbidden reads and writes against the rules. |

## Extra checks (not from the reel)

- **Headers:** HTTPS with HSTS, no framing of sensitive pages, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`.
- **Cost and abuse:** know what happens if someone floods the app. Spending limits or a free plan; rate limiting or app attestation where it matters.
- **Dependencies:** run the package audit, then judge whether each finding applies. Do not force-upgrade blindly.
- **Accounts:** two-factor authentication on the hosting, database, domain and GitHub accounts.
- **Personal data:** list what is public on purpose (email, phone) and tell the user.
- **Errors and logs:** no stack traces, secrets or personal data shown to visitors.

## Report

1. One-line verdict.
2. A table: item, result, one line of evidence.
3. Fails first, ordered by what an attacker could actually do, each with its fix.
4. What was not tested, and why.

Offer to fix; do not fix or deploy without a yes.
