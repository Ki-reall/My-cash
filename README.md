# My cash

A phone-first income and expense tracker: balance, monthly totals, categories with subcategories, notes, four languages and four currencies.

This repository holds only the app. It contains no financial data.

## Where the data lives

All data is one JSON file (`data/finance.json`) in a separate **private** repository, `Ki-reall/My-cash-data` by default. The app reads it when it opens and writes it after every change, so every save is also a commit you can roll back to.

The browser keeps only the GitHub access token. If a save fails (no connection), the unsent version is held on the phone until it goes through, then removed.

## Setup

1. Create a private repository `My-cash-data` (empty is fine).
2. Turn on GitHub Pages for this repository: Settings → Pages → Deploy from a branch → `main` / root.
3. Create a fine-grained personal access token with access to `My-cash-data` only and **Contents: Read and write**.
4. Open the Pages address on the phone, paste the token on the first screen and tap **Save and sync**. Then add it to the home screen (Share → Add to Home Screen).
