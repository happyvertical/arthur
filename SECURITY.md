# Security Policy

## Reporting a vulnerability

Please report vulnerabilities privately. Do not open a public issue, discussion, or pull request
for a security problem.

1. Preferred: use GitHub Private Vulnerability Reporting. Open the **Security** tab of
   [happyvertical/arthur](https://github.com/happyvertical/arthur/security) and choose
   **Report a vulnerability**.
2. Alternative: email security@happyvertical.com. This mailbox is not confirmed live yet, so
   prefer the GitHub route.

## What to include

- A description of the problem and its impact.
- Steps to reproduce, or a proof of concept.
- The version or commit, and your operating system.
- Do not include real secrets or private data.

## Supported versions

Arthur has no release yet. Only the `main` branch is looked at.

## What to expect

Reports are handled on a best-effort basis. No response or fix timelines are promised.

## Scope notes

- The app runs locally on the owner's machine and keeps its data in a local SQLite database.
- The assistant uses the owner's own AI account. Keys belong in `apps/app/.env`, which must never
  be committed. If you find a committed key, report it as a vulnerability.
- Problems in the shared toolkit may belong in
  [happyvertical/smrt](https://github.com/happyvertical/smrt). If unsure, report here privately
  and we will route it.
