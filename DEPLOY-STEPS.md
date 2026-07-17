# Digihub App — Deploy Steps (No Terminal)

## Files in this folder
- `index.html` → puri app (dashboard + notekeeper + expense + ads tracker)
- `worker.js` → Cloudflare Worker entry (already ready, kuch edit nahi karna)
- `wrangler.jsonc` → Worker config (already ready)

## Step 1 — GitHub pe naya repo
1. github.com pe login karo → **New repository** → name do `digihub-app` → **Create**.
2. Repo khulne ke baad **"uploading an existing file"** link pe click karo.
3. Teeno files (`index.html`, `worker.js`, `wrangler.jsonc`) ek saath **drag & drop** karo.
4. Neeche **Commit changes** dabao.

⚠️ Pehle wali site jaisa issue na ho — GitHub ke web editor mein file **type karke edit mat karo**, sirf apni local file **upload/drag-drop** karo. Isse encoding corrupt nahi hoga.

## Step 2 — Cloudflare Workers se connect
1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Connect to Git**.
2. Apna GitHub account connect karo, `digihub-app` repo select karo.
3. Build settings mein kuch change mat karo (koi build command nahi chahiye, static hai) → **Save and Deploy**.
4. 1-2 minute mein worker live ho jayega (e.g. `digihub-app.<your-subdomain>.workers.dev`).

## Step 3 — Custom domain (optional)
Agar apna domain lagana hai (jaise `digihub.business` wala setup):
1. Worker ke **Settings → Domains & Routes** mein jao.
2. **Add Custom Domain** → apna domain/subdomain daalo (e.g. `app.digihub.business`).
3. Cloudflare khud DNS set kar dega agar domain already Cloudflare pe hai.

## Data kahin persist hoti hai?
Filhaal app apna data browser storage (Claude preview mein `window.storage`) use karta hai jo sirf yahin chalega. Jab yeh live site pe jayega, hume iska data storage **localStorage ya ek chhoti backend (jaise Cloudflare KV/D1)** se connect karna hoga taaki data browser band karne ke baad bhi safe rahe. Yeh agla step hai — bata dena jab is par kaam karna ho, maine pehle bhi tumhare liye D1/KV Cloudflare pe set kiya hai.

## Next changes?
Bas bolna kya badalna hai — colors, categories, naya section, reminder ka style, sab customizable hai.
