# Finance Tracker — Deployment Guide

A full AI-powered finance tracker. Users type natural language, AI parses it into structured data. Data saves in the browser (localStorage) so it persists between visits.

## What's in this folder

```
finance-tracker/
├── index.html      ← The entire app (frontend)
├── api/
│   └── parse.js    ← Serverless function (keeps your API key secret)
├── vercel.json     ← Vercel routing config
└── README.md       ← This file
```

---

## Step-by-step deployment (Vercel — free)

### Step 1 — Get your Anthropic API key

1. Go to https://console.anthropic.com
2. Sign in (or create a free account)
3. Click **API Keys** in the left sidebar
4. Click **Create Key**, give it a name like "finance-tracker"
5. Copy the key — it looks like `sk-ant-api03-...`
   ⚠️ Save it somewhere safe, you won't see it again

---

### Step 2 — Put your files on GitHub

You need a free GitHub account: https://github.com

1. Go to https://github.com/new
2. Name it something like `finance-tracker`
3. Set it to **Private** (recommended — keeps your code to yourself)
4. Click **Create repository**
5. On the next page, click **uploading an existing file**
6. Drag and drop ALL files from this folder:
   - `index.html`
   - `vercel.json`
   - The `api` folder (with `parse.js` inside)
7. Click **Commit changes**

---

### Step 3 — Deploy on Vercel

1. Go to https://vercel.com and sign up with your GitHub account
2. Click **Add New → Project**
3. Find your `finance-tracker` repo and click **Import**
4. Leave all settings as default — don't change anything
5. Click **Deploy**
6. Wait ~30 seconds — Vercel builds it

---

### Step 4 — Add your API key (SECRET — never share this)

1. In your Vercel project dashboard, go to **Settings → Environment Variables**
2. Click **Add**
3. Name: `ANTHROPIC_API_KEY`
4. Value: paste your key from Step 1
5. Make sure **Production**, **Preview**, and **Development** are all checked
6. Click **Save**
7. Go back to **Deployments**, click the three dots on your latest deployment, click **Redeploy**

---

### Step 5 — Share your app!

Your app is now live at something like:
```
https://finance-tracker-yourname.vercel.app
```

Share that URL with anyone — they each get their own private data stored in their browser. The API key stays secret on the server.

---

## How the app works

- **Type naturally**: "spent 120 TL on coffee", "got salary 25000", "bought BIST stocks 2000"
- **AI parses** the text into: type, amount, category, date
- **Data saves** automatically in the browser (localStorage) — no account needed
- **Charts update** live: daily breakdown, spending by category, net cash flow
- **Budget goals**: set monthly limits per category, track with a progress bar
- **AI insights**: after 3+ entries, Claude analyses your patterns
- **Export CSV**: download all your data anytime
- **Multi-currency**: switch between ₺ TL, $ USD, € EUR, £ GBP

---

## Costs

- **Vercel**: Free tier is more than enough (100GB bandwidth/month)
- **Anthropic API**: Very cheap — roughly $0.001 per transaction parsed
  - 1000 transactions ≈ $1

---

## Troubleshooting

**"Could not parse" error**: The API key might not be set. Check Step 4 again.

**App is empty after refreshing**: This is normal if you're on a different device — localStorage is per-device.

**Want to share data between devices**: This would require a database. Let me know and I can add that.
