# Bite — ReleasePilot demo application

Independent demo repository; no ReleasePilot controller history.

Setup: `npm.cmd ci --ignore-scripts`, `npm.cmd run build`, `npm.cmd run bite:production`.
Requires Node >=22.13. Baseline uses original UI. The redesign branch enables
the polished presentation behind server-issued `menu_redesign` assignment.
Preview: `/?preview=redesign`; fallback: `/?preview=original`.
Previews and simulated traffic are not human preference or rollout proof.
Copy .env.example to .env for local configuration. Only SDK credentials are needed
by this app; management credentials belong in the separate ReleasePilot service.
No real payment or restaurant orders. PR merges and release permissions require the owner.
