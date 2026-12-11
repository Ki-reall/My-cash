# My cash

A phone-first income and expense tracker: balance, monthly totals, categories with subcategories, notes, four languages and four currencies.

Open it on the phone from GitHub Pages and add it to the home screen (Share → Add to Home Screen).

## Data

All data lives in one JSON file in a GitHub repository (by default `data/finance.json` in this repo). To connect, open **Settings → GitHub sync** on the phone and paste a fine-grained personal access token that has **Contents: read and write** access to that repository only. The token is kept only in the phone's browser and is never committed.

The phone also keeps a local copy, so the app opens instantly and changes made offline are sent once it is back online.
