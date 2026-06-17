# 🌙 Ferberly

**Sleep training support for tired parents.**

---

## Deploy in 5 minutes (free, no coding needed)

### Step 1 — Get the code onto GitHub

1. Go to [github.com](https://github.com) and sign up for a free account (or log in)
2. Click the **+** icon → **New repository**
3. Name it `ferberly`, set it to **Private**, click **Create repository**
4. On your computer, unzip the Ferberly folder you downloaded
5. Follow the "push an existing repository" instructions GitHub shows you, OR use GitHub Desktop (free app) to drag and drop the folder in

> **Easiest option:** Use [GitHub Desktop](https://desktop.github.com/) — drag the ferberly folder in, click Publish Repository.

---

### Step 2 — Deploy to Vercel (free)

1. Go to [vercel.com](https://vercel.com) and sign up with your GitHub account
2. Click **Add New Project**
3. Find and select your `ferberly` repository
4. Vercel will auto-detect it as a Vite project — **don't change any settings**
5. Click **Deploy**
6. In ~60 seconds you get a live URL like `ferberly.vercel.app` 🎉

---

### Step 3 — Share it

- Send the Vercel URL to your partner — they open it in Safari/Chrome and create an account
- To install on iPhone: open in **Safari** → tap the **Share** button → **Add to Home Screen** → it appears as an app icon, full screen, no browser bar
- To install on Android: open in **Chrome** → tap the **⋮ menu** → **Add to Home Screen**

---

### Step 4 — Custom domain (optional, ~NZ$15/year)

1. Buy a domain at [Namecheap](https://namecheap.com) (e.g. `ferberly.app` or `ferberly.co.nz`)
2. In Vercel → your project → **Settings** → **Domains** → add your domain
3. Follow the DNS instructions Vercel gives you (copy 2 records into Namecheap)
4. Done — live on your own domain in minutes

---

## Local development (optional)

If you want to make changes locally:

```bash
npm install
npm run dev
```

Open http://localhost:5173

To build for production:
```bash
npm run build
```

---

## Adding an app icon

Replace `public/icon.png` with your own 512×512px PNG.

Design tip: a crescent moon on a navy circle looks great. You can make one free at [canva.com](https://canva.com).

---

## Future: Real App Store

When you're ready to publish to the App Store:
1. This React codebase wraps into a native app using **Capacitor** (ionic.io)
2. You'll need an Apple Developer account (NZ$149/year) and a Mac with Xcode
3. A developer can do the Capacitor wrap + submission in ~10–15 hours
4. The web app you're sharing now is a perfect way to get early users and feedback first

---

Built with React + Vite. Deployed free on Vercel.
