# ⚡ VarsityChat — Live Chat Agent for TrueVarsity.com

A fully custom AI-powered live chat system built for TrueVarsity.com with real-time visitor tracking, AI bot (Ace), Shopify order lookup, and a premium admin dashboard.

## 🚀 Features

- 🤖 AI Agent "Ace" powered by Claude AI
- 📍 Real-time IP & location tracking
- 💬 Live chat with Socket.io
- 🛒 Shopify order lookup by email
- 📊 Analytics dashboard
- 👥 Multi-agent support
- 🔔 Sound notifications until answered
- 📱 Mobile-ready widget
- 🚫 IP ban system
- ⚡ Quick reply shortcuts

## 📁 Project Structure

```
varsitychat/
├── backend/
│   ├── server.js          # Main Node.js + Socket.io server
│   ├── schema.sql         # Supabase database tables
│   ├── package.json
│   └── .env.example       # Environment variables template
├── frontend/
│   ├── admin.html         # Admin dashboard
│   └── widget.js          # Chat widget for Shopify
└── vercel.json            # Deployment config
```

## ⚙️ Setup

### 1. Supabase — Run Schema
Go to Supabase → SQL Editor → paste contents of `backend/schema.sql` → Run

### 2. Environment Variables
Copy `.env.example` to `.env` and fill in:
- `SUPABASE_URL` — your Supabase project URL
- `SUPABASE_SERVICE_KEY` — your Supabase secret key
- `ANTHROPIC_API_KEY` — your Claude API key
- `SHOPIFY_STORE_URL` — truevarsity.myshopify.com
- `SHOPIFY_ADMIN_TOKEN` — from Shopify Admin → Apps → API

### 3. Deploy Backend (Railway)
1. Go to railway.app
2. New project → Deploy from GitHub → select varsitychat
3. Add environment variables
4. Copy your Railway URL

### 4. Deploy Frontend (Vercel)
1. Go to vercel.com
2. Import GitHub repo → varsitychat
3. Add environment variables
4. Deploy

### 5. Add Widget to Shopify
Add to Shopify theme → theme.liquid before `</body>`:
```html
<script src="https://cdn.socket.io/4.6.1/socket.io.min.js"></script>
<script src="https://your-vercel-url.vercel.app/widget.js"></script>
```

## 🔑 Admin Login
- Email: admin@truevarsity.com
- Password: truevarsity2026

## 📞 Support
- Email: contact@truevarsity.com
- Phone: +1 (224) 5913358
