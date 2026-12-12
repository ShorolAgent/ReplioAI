# ReplioAI

**Track Every Earning. Manage Every Opportunity.**

ReplioAI is a personal Web3 income & portfolio tracker: airdrops, staking, NFTs, ambassador income, X (Twitter) income, campaigns, other income, expenses, analytics and a deadline calendar — in one dark, premium dashboard.

## Features

- Overview: net worth, monthly/lifetime income, invested, profit & loss, ROI, pending rewards, unclaimed airdrops, staked assets
- Full add / edit / delete with search and filters in every section
- Daily / weekly / monthly / yearly income charts and 8 analytics charts with date, category and project filters
- USD + BDT display
- Calendar reminders for claim deadlines, snapshots, TGEs, staking unlocks, listing expirations, campaign deadlines and expected payments
- Export to CSV and PDF, JSON backup / restore

## Run it

This is a single self-contained `index.html` — no build step.

- **Vercel:** import this repository and deploy with the default settings (static site).
- **Locally:** open `index.html` in a browser, or serve the folder with any static server.

## Notes

- Accounts use Supabase Auth: register with email + password, verify via the email confirmation (6-digit code entry supported, confirmation link also works), then wait for admin approval. The admin (shorol870@gmail.com) approves/rejects/blocks users from the in-app Admin Panel; only approved users can open the dashboard.
- Records are stored in your browser; use Settings → JSON backup to move data between devices.
- Crypto prices in this standalone copy are a dated snapshot editable in Settings. The live-price version runs separately.
- Wallet connection is optional and read-only. Never enter a seed phrase or private key anywhere.

**ReplioAI – Your Entire Web3 Financial World, One Dashboard.**
