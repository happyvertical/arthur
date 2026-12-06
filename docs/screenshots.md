# Screenshot plan

Screenshots are a gate for Open beta (current light and dark shots) and for Launched (2x/4K capture
kit). None exist yet, and the site and README say so. This plan is the placeholder until the app
can be captured.

## Rules

- Capture from the running app (`pnpm dev:app`), never mock-ups.
- Seeded, invented data only: no real names, figures, keys or paths. Use a throwaway
  `SMRT_DATA_DIR` outside the checkout.
- Light and dark for every shot, 2x pixel density, one window size for the whole set
  (1440 by 900 points).
- Files go in `docs/screenshots/` as `NN-name-light.png` and `NN-name-dark.png`.
  `/screenshots/` at the repo root is gitignored and is for local scratch only.

## Shots

1. `01-start`: a fresh app, the first-run onboarding.
2. `02-connect-ai`: connecting an AI account (key field empty).
3. `03-assistant-adds-model`: the assistant proposing a model and fields, with the approval card.
4. `04-list-and-form`: a list and its form with invented records.
5. `05-calculated-field`: a calculated field on a record.
6. `06-report`: a report over the seeded data.
7. `07-drafts-publish`: a draft waiting to be published.
8. `08-history-undo`: change history with an undo.

## Still to do

- A script that seeds the data and drives the capture, so the set can be refreshed after UI
  changes (issue #6).
- The motion kit for Launched: silent 16:9 and 9:16 clips of shots 3, 5 and 8.
- Blocked on a stable first run: the launch smoke failure in happyvertical/smrt#5764 affects the
  packaged app, not running from source, so capture can start from source now.
