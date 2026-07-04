# QuickPay Banking App (Demo)

A single-file, OPay-style mobile banking simulator built with plain HTML/CSS/JS. No build step, no server, no dependencies — just open `index.html`.

**New in this version:** Electricity bill payments now let you choose a DISCO (electricity provider), pick Prepaid or Postpaid, and on successful **Prepaid** payment a 20-digit recharge token is generated and shown on the receipt with a **Copy Token** button — the same way real prepaid meters give you a token to key into the meter.

⚠️ This is a demo/simulation app for learning and prototyping. It does not move real money and is not connected to any real bank or DISCO.

---

## Run it locally

Just double-click `index.html`, or serve it with any static server:

```bash
npx serve .
```

(Serving over `http://` rather than opening via `file://` avoids some browser `localStorage` quirks.)

---

## Deploy to GitHub Pages

1. Create a new GitHub repository and push this folder:
   ```bash
   git init
   git add .
   git commit -m "QuickPay banking demo"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`.
4. Save. Your app will be live at:
   `https://<your-username>.github.io/<repo-name>/`

---

## Deploy to Vercel

**Option A — Vercel dashboard**
1. Push this folder to a GitHub repo (see steps above).
2. Go to [vercel.com/new](https://vercel.com/new) and import the repo.
3. Framework preset: **Other** (no build command needed — it's static HTML).
4. Click **Deploy**.

**Option B — Vercel CLI**
```bash
npm install -g vercel
vercel
```
Follow the prompts (Vercel will detect the static `index.html` automatically). The included `vercel.json` ensures the app loads correctly on refresh.

---

## Notes on data persistence

The app uses `localStorage` in the browser to save balances, transactions, and settings between visits. This only works reliably when the page is served over `http://`/`https://` (GitHub Pages and Vercel both serve this way) — it is unreliable when opened directly from disk via `file://`.
