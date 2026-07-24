# Get Your APK — Zero Local Installs Needed

## What you have
A complete PWA game in 3 files:
- `index.html` — the entire game
- `manifest.json` — makes it installable
- `sw.js` — enables offline play
- `icon-192.png` / `icon-512.png` — app icons

---

## Step 1 — Host on GitHub Pages (free, 2 minutes)

1. Go to https://github.com → sign in → **New repository**
   - Name: `dilkasuran-arcade`
   - Public ✓ → **Create repository**

2. Upload all 5 files (drag & drop into the repo page)

3. Go to **Settings → Pages → Branch: main → Save**

4. Your game is live at:
   `https://YOUR_USERNAME.github.io/dilkasuran-arcade/`

   ✅ Test it in your phone's browser right now — it already works!

---

## Step 2 — Convert to APK with PWABuilder (free, 5 minutes)

1. Go to **https://www.pwabuilder.com**

2. Paste your URL:
   `https://YOUR_USERNAME.github.io/dilkasuran-arcade/`
   → Click **Start**

3. PWABuilder scores your PWA and shows packaging options.
   Click **Package for stores**

4. Select **Android** → Choose **"Google Play"** (AAB for Play Store)
   OR **"Android APK"** (sideload directly to any phone)

5. Click **Download** — you get a `.aab` or `.apk` file in seconds.

---

## Step 3a — Install APK directly on your Android phone

1. Copy the `.apk` to your phone (email, WhatsApp, USB)
2. Tap it → Allow "Install from unknown sources" if prompted
3. Play immediately — no Play Store needed!

---

## Step 3b — Upload AAB to Google Play (optional)

Follow the same steps as in `UPLOAD_GUIDE.md` from the previous package:
- Create Google Play Console account ($25 one-time)
- Create app → upload AAB → fill store listing → submit

---

## Alternative: Skip GitHub Pages entirely

If you don't want to host it, you can use **PWABuilder's local upload**:
1. Zip all 5 files into `dilkasuran.zip`
2. On https://www.pwabuilder.com, click **"Zip a local app"**
3. Upload the zip → get your APK instantly

---

## Play directly in browser (no installation at all)

Just open `index.html` in any browser — the game runs perfectly.
On mobile Chrome: tap the **⋮ menu → Add to Home Screen** for an
app-like shortcut with no APK needed at all.

---

## File size summary
| File | Size |
|---|---|
| index.html | ~28 KB |
| manifest.json | ~0.5 KB |
| sw.js | ~0.8 KB |
| icon-192.png | ~8 KB |
| icon-512.png | ~35 KB |
| **Total** | **~72 KB** |

The entire game is smaller than a single photo on your phone.
