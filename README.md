# Wealth Tracker

A simple personal finance tracker that runs in one HTML file. At each month end you enter the balances of your savings, investments and retirement accounts. The page then shows totals, charts, growth (MoM / QoQ / YoY / YTD) and a 12-month grid. All amounts are in Indian Rupees (₹).

There is no server, no login and nothing to install. Your numbers are stored **only in your own browser**.

---

## Features

| Area | What it does |
|---|---|
| **KPIs** | Total wealth, MoM / QoQ / YoY / YTD change, average monthly growth, liquid-savings share, top mover |
| **Filters** | "As of" month, comparison period (MoM / QoQ / YoY / YTD), calendar year |
| **Dashboard** | Calendar-year chart stacked by Savings / Investments / Retirement, allocation split, growth % chart, performance table per item with 12-month trend |
| **12-Month Grid** | Calendar year or last 12 months; rows by line item, institution, type or group. Total, MoM % and group subtotals pinned at the top. Each cell has ▲ / ▼ / – versus the previous month; hover for the % and ₹ change |
| **Monthly Entry** | Fill in month-end balances, copy last month's values, save a snapshot. Unsaved edits are kept as a draft. Saving one month never changes another |
| **Admin** | Add banks / brokers / employers and tick the types held at each (Savings Account, FD, Mutual Funds, Stocks, PPF, EPF…). Add your own types. KPI definitions and formulas |
| **Number format** | Header switch between full Indian grouping (₹1,28,670) and short form (₹1.28L, ₹2.4Cr) |
| **Works on phones** | Responsive layout; on phones the pages move into a ☰ menu, KPIs become a swipeable strip, and tapping a number shows its tooltip |
| **About** | A short intro pop-up on first visit; reopen it any time from **ⓘ About** (in the ☰ menu on phones) |
| **Export** | Excel workbook (grid view, monthly summary, all saved data) and a JSON backup you can restore |

---

## Use it locally

1. Download `index.html`.
2. Double-click it to open it in Chrome, Edge or Firefox.
3. Go to **Admin**, add where your money is held and tick the types held there.
4. Each month end, go to **Monthly Entry**, enter the balances and click **Save snapshot**.

To see how it works first, use **Admin → Load sample data**. Click **Reset everything** before you enter real figures.

---

## Host it on GitHub Pages

GitHub Pages gives you a free web address such as `https://<your-username>.github.io/wealth-tracker/`.

> **Your financial numbers are never uploaded.** Only the empty app (`index.html`) goes to GitHub. The values you type stay in the browser of each device you use. Don't commit any JSON backup or Excel export to the repository.

### Option A: GitHub website (no tools needed)

1. **Create an account** at [github.com](https://github.com) if you don't have one.
2. **Create a repository:** click **+** (top right) → **New repository**.
   - Repository name: `wealth-tracker`
   - Visibility: **Public** (free GitHub Pages needs a public repository unless you have a paid plan). The code is public; your data is not.
   - Tick **Add a README file** only if you won't upload this one.
   - Click **Create repository**.
3. **Upload the files:** on the repository page click **Add file → Upload files**. Drag in `index.html` and `README.md`, then click **Commit changes**.
4. **Turn on Pages:** go to **Settings → Pages**.
   - Source: **Deploy from a branch**
   - Branch: **main**, folder **/ (root)** → **Save**
5. **Wait 1–2 minutes**, then refresh the Pages settings page. It shows your site address:
   `https://<your-username>.github.io/wealth-tracker/`
6. **To update later:** open the repository → **Add file → Upload files**, upload the new `index.html` (it replaces the old one) → **Commit changes**. The site refreshes within a couple of minutes.

### Option B: Command line (Git)

1. Install Git from [git-scm.com](https://git-scm.com/download/win) and reopen PowerShell.
2. Create an empty repository named `wealth-tracker` on github.com (step 2 above, with no README ticked).
3. In this folder run:

```powershell
git init
git add index.html README.md
git commit -m "Wealth Tracker"
git branch -M main
git remote add origin https://github.com/<your-username>/wealth-tracker.git
git push -u origin main
```

4. Turn on Pages as in step 4 of Option A.
5. To publish later changes:

```powershell
git add index.html README.md
git commit -m "Update tracker"
git push
```

### Keep backups and exports out of the repository (Option B)

Create a file named `.gitignore` in this folder containing:

```
*.json
*.xls
*.xlsx
```

---

## Where your data is stored

- Data is saved in the browser's **localStorage** and is tied to the **browser + address** you open it from.
- The local file (`file:///…/index.html`) and the hosted site (`https://…github.io/…`) are **different addresses**, so each has its own separate data. The same goes for different browsers, devices and private / incognito windows.
- **Moving your data to the hosted site (or a new device):**
  1. In the old copy: **Admin → Backup (JSON)**.
  2. In the new copy: **Admin → Restore** and pick that file.
- Clearing browser data / cookies for the site deletes the tracker's data. **Take a JSON backup regularly**, for example each month after saving the snapshot.
- Anyone using the same browser profile on the same device can open the page and see the numbers.

---

## How numbers are calculated

| Metric | Formula |
|---|---|
| Total wealth | Sum of all line-item balances in the "As of" month |
| MoM change | (This month − last month) ÷ last month |
| QoQ change | (This month − 3 months earlier) ÷ value 3 months earlier |
| YoY change | (This month − 12 months earlier) ÷ value 12 months earlier |
| YTD change | (This month − December of prior year) ÷ December value |
| Avg monthly growth | (Now ÷ Start)^(1 ÷ months) − 1, using the earliest snapshot within the last 12 months |
| Liquid savings share | Savings group ÷ Total wealth |
| Allocation share | Item value ÷ Total wealth |

- Only **saved** snapshots are used. Drafts are ignored.
- A blank field means "not entered", not zero.
- "n/a" means the comparison month has no saved snapshot.
- Growth includes new money added or withdrawn, so it is **not** the same as investment return.

---

## Adding a new year

Nothing needs to be set up. In **Monthly Entry**, pick the new month (e.g. January 2027), enter the values and save. The year then appears in the **Calendar year** filter. Use **Last 12 months** in the grid to view across years.

---

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS and JavaScript, no external libraries) |
| `README.md` | This guide |
