# Kharcha 1.1

A personal income and expense tracker that runs entirely in your browser. It is a single `index.html` file with no build step, no dependencies and no server. Your data is stored on your own device and is never sent anywhere.

Designed for phones: large tap targets, high-contrast colors, light and dark mode, and it can be added to your home screen so it opens like an app.

## Features

**Transactions**
- Log income, expenses and transfers between your own accounts
- Each entry has an amount, account, category, date and optional note
- Edit or delete any transaction; deletes can be undone for a few seconds

**Accounts and balances**
- Multiple accounts: cash, bank, credit or debit card, mobile wallet, savings, other
- Opening balance and color per account; a credit card can go negative to show what you owe
- Live balance for every account and a total across all of them

**Categories**
- Starts with common income and expense categories
- Add, rename or delete your own, in Settings or directly from the transaction form

**Activity**
- Browse month by month, filter by type or account, search notes
- Entries are grouped by day with a daily total

**Reports**
- Monthly or yearly view, compared with the previous period
- Profit and loss statement with a line for each category
- Income versus expenses chart (tap a month to open it)
- Spending by category with share of total and change since the last period
- Income sources, spending by account and your five largest expenses
- Export the profit and loss statement as CSV
- Transfers between your own accounts are excluded, since they are not earnings or spending

**Settings and backup**
- Currency symbol (default `Rs`) and a decimals on/off switch
- Export all data to a JSON file and import it back
- Erase all data

## Use it

1. Publish the repository with GitHub Pages (Settings, then Pages, then deploy from the `main` branch root).
2. Open the Pages address on your phone.
3. Add it to your home screen:
   - **iPhone (Safari):** Share, then Add to Home Screen
   - **Android (Chrome):** menu, then Add to Home screen or Install app

You can also open `index.html` directly in a desktop browser to try it.

## Your data

- Everything is saved in your browser's `localStorage` on the device you use. There is no account and no online storage.
- **Nothing syncs between devices.** Phone and laptop each have their own separate data. To move data between them, use Export backup on one and Import backup on the other.
- Clearing your browser's site data, or losing the phone, deletes your data. Export a backup now and then and keep it somewhere safe.
- On iPhone, the home screen app and Safari keep separate storage, so data entered in one does not appear in the other.
- Data is not encrypted on the device. Anyone who can unlock your phone can open the app.
- **Never commit an exported backup to this repository.** It contains your real financial data.

## Working offline

Your data always lives on the device, so the app keeps working without a connection once it has loaded. Launching it from the home screen with no connection at all depends on your browser's cache. A service worker would make this fully reliable, but it is not included because it needs a second file.

## Security

- A Content Security Policy blocks all network requests and allows only the app's own code to run, so the app cannot send your data anywhere.
- Everything read from storage or an imported backup is validated field by field and rebuilt with strict types, so a damaged or tampered backup cannot break the app or inject code.
- All text shown on screen is escaped.
- CSV exports neutralize text that a spreadsheet would treat as a formula.
- The app refuses to run inside another site's frame.

**Hosting tip:** every project under `yourname.github.io` shares one browser storage area. Host this app in its own repository with nothing else under the same address, or use a custom domain, so no other page you publish can read your data.

## Editing the app

The whole app is in `index.html` (HTML, CSS and JavaScript together).

The Content Security Policy only allows the exact script that was present when the hash was last computed. After you change anything inside the script, run:

```
python3 update-csp.py index.html
```

If you skip this, the browser will refuse to run the script and the page will appear blank.

Changes to the HTML or CSS outside the script do not need this step.

### Files

| File | Purpose |
| --- | --- |
| `index.html` | The complete app |
| `update-csp.py` | Recomputes the script hash in the Content Security Policy after you edit the script |
| `README.md` | This file |

## Technical notes

- Plain HTML, CSS and JavaScript. No frameworks, no external fonts, libraries or network requests.
- Data is stored under a single `localStorage` key as one JSON object. Amounts are stored as whole cents to avoid rounding errors.
- Account balances and reports are calculated from the transaction list each time, so they cannot drift out of step with your entries.
- The manifest and home screen icons are generated by the page itself.

## Limitations

- No sync between devices
- No built-in encryption or passcode
- No recurring transactions, budgets or multiple currencies
- Home screen launching without any connection is not guaranteed (see Working offline)
