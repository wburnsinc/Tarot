
# 🚀 PhantomTarot — Deployment & Launch Guide

## Option A: Deploy on Base44 (Recommended — Already Built Here)
Your app is LIVE on Base44 right now. To publish:
1. Click "Publish" in the Base44 dashboard top bar
2. Set a custom domain in Settings → Custom Domain
3. That's it — Base44 handles hosting, database, auth, and integrations

---

## Option B: Self-Host on Any VPS / Cloud (Vite + Node backend)

### Prerequisites
- Node.js 18+
- A Base44 account (for the SDK, database, and AI integrations)
- OR: swap out base44 SDK for your own backend (Supabase, Firebase, etc.)

### Steps
```bash
# 1. Clone / unzip your project
cd phantom-tarot

# 2. Install dependencies
npm install

# 3. Set environment variables
cp .env.example .env
# Add your BASE44_APP_ID and BASE44_TOKEN

# 4. Build for production
npm run build

# 5. Preview build locally
npm run preview

# 6. Deploy dist/ folder to:
#    - Netlify: drag-drop the dist/ folder
#    - Vercel: vercel --prod
#    - Nginx: serve dist/ as static files
#    - Cloudflare Pages: connect repo, build command: npm run build, output: dist
```

### Netlify (easiest static host)
```
Build command: npm run build
Publish directory: dist
```
Add a netlify.toml:
```toml
[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### Vercel
```bash
npm i -g vercel
vercel --prod
# Follow prompts: framework = Vite, output = dist
```

### Docker
```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

nginx.conf:
```nginx
server {
  listen 80;
  root /usr/share/nginx/html;
  index index.html;
  location / { try_files $uri $uri/ /index.html; }
}
```

---

## 🔑 Admin First Login
1. Register a new account via /register
2. In Base44 dashboard → Users → set that user's role to "admin"
3. Log in — you'll now see the Admin tab in your profile dropdown

## ⚙️ First-Time Setup (after login as admin)
1. Go to /admin → Settings tab
2. Set Course Price and Subscription Price
3. Click "Generate 25 Lessons & Tests" (takes ~5 min)
4. Add products in the Products tab
5. Invite your first users via Users tab → Invite

## 💳 Payments
The checkout form collects card info and stores the last 4 digits.
It does NOT process real payments — orders sit as "pending" until you:
1. Manually process payment offline / via your payment processor
2. Then click "Approve" in Admin → Orders to grant access

To integrate real Stripe payments, replace CheckoutForm with Stripe Elements
and add a backend function to handle payment intents.

## 📋 Routes Reference
| Route | Page | Access |
|-------|------|--------|
| / | Home | Public |
| /school | Tarot School | course/subscriber + approved, or admin |
| /school/lesson/:id | Lesson Detail | Same as school (lesson 1 is free) |
| /community | Community | All (posting requires subscriber + approved) |
| /shop | Shop | All |
| /pricing | Pricing | All |
| /dashboard | Dashboard | Authenticated |
| /voice-readings | Voice Readings | subscriber + approved, or admin |
| /profile | Profile | Authenticated |
| /notifications | Notifications | Authenticated |
| /certificate | Certificate | Authenticated |
| /admin | Admin Panel | admin role only |
| /live | Live Host | subscriber or admin |
