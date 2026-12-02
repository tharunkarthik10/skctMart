# SKCT Mart (MakerMarT) — Stack, Storage, Limits & Monthly Maintenance

> Last documented: 2026-12-02

---

## 1. Current Tech Stack

### Frontend (`skctMart/frontend`)
- **Framework & Build:** React `^19.2.6`, React Router DOM `7.18.1`, Vite `^8.0.12` (`frontend/package.json`)
- **Styling:** Tailwind CSS `^4.3.0` (`@tailwindcss/postcss`, `@tailwindcss/forms`, `@tailwindcss/container-queries`)
- **HTTP & Realtime:** `axios` (`^1.18.1`), `socket.io-client` (`^4.8.3`)
- **Auth Client:** `@supabase/supabase-js` (`^2.107.0`) supporting Email/Password and Google OAuth (`frontend/src/pages/Login.jsx`), wrapped with a local/demo `localStorage` fallback (`frontend/src/supabaseClient.js`)
- **Image Optimization:** Client-side canvas compression (`maxWidth: 1280`, `maxHeight: 1280`, `quality: 0.75`, WebP with JPEG fallback) in `frontend/src/utils/imageCompressor.js`

### Backend (`skctMart/backend`)
- **Server & Realtime:** Node.js (ESM), Express `^5.2.1`, Socket.IO `^4.8.3` (`backend/server.js`, `backend/services/socketService.js`)
- **Database & ORM:**
  - **Target:** PostgreSQL via Prisma `^7.8.0` + `@prisma/adapter-pg` + `pg` (`backend/prisma/schema.prisma` — 9 models: `User`, `Bid`, `Component`, `Order`, `Chat`, `Message`, `Event`, `News`, `ProblemStatement`)
  - **Currently Active Fallback:** Because `DATABASE_URL` is not set in `backend/.env`, `backend/config/prisma.js` writes to a local JSON file (`backend/data/mock_db.json`). `backend/services/orderService.js` also falls back to Supabase's `Order` table.
- **Auth Verification:** Supabase Auth (`@supabase/supabase-js` `^2.110.3`) in `backend/middleware/authMiddleware.js` (with dev/demo token fallbacks)
- **Object Storage:** Cloudflare R2 via AWS S3 SDK (`@aws-sdk/client-s3`, `@aws-sdk/s3-request-presigner`) in `backend/services/storageService.js`
- **Payments:** `razorpay` `^2.9.6` (`backend/services/paymentService.js`, `backend/controllers/paymentController.js`), currently running without live `RAZORPAY_KEY_ID` / `RAZORPAY_KEY_SECRET` in `backend/.env`
- **Scheduled Jobs & Feeds:** `node-cron` `^4.6.0` (`backend/services/cronService.js`) + `rss-parser` `^3.13.0` (`backend/services/newsService.js`) fetching BBC, NYT, and The Verge RSS feeds every 4 hours; external hackathon listings cached in memory for 30 minutes (`backend/services/scraperService.js`)
- **Maker AI Assistant:** Built-in keyword/rule-based responder in `backend/routes/aiRoutes.js` (no external LLM API cost)
- **Hosting / Deployment:** Currently configured for local development (`http://localhost:5173` and `http://localhost:5001`); no deployment config (`vercel.json`, `render.yaml`, `Dockerfile`) is present in the repository yet.

---

## 2. Where Images, Texts, and Chat Data Are Stored

### Images
1. **Compression:** Images are resized and converted to `.webp`/`.jpg` in the browser via `frontend/src/utils/imageCompressor.js` (`1280×1280` max for listings/events, `1200×1200` max in chat).
2. **Primary Storage (Cloudflare R2):**
   - `frontend` requests a presigned upload URL from `POST /api/upload/presigned-url` (`prefix`: `components`, `chat`, or `events`, expiring in `3600` seconds).
   - The browser `PUT`s the compressed image directly to Cloudflare R2 and stores the resulting `https://pub-*.r2.dev/...` public URL in the database.
3. **Automatic Fallback (Base64 in DB):**
   - When `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME`, `R2_ENDPOINT`, or `R2_PUBLIC_URL` are missing in `backend/.env`, `POST /api/upload/presigned-url` fails and the frontend falls back to storing `compressed.dataUrl` (`data:image/webp;base64,...`) directly inside the DB record (`ListComponent.jsx`, `EditComponent.jsx`, `PostEventModal.jsx`, `EngineerChat.jsx`, `Inbox.jsx`).
4. **User Avatars:** Read from Supabase / Google OAuth `user_metadata` (`avatar_url` / `picture`), with a placeholder fallback (`frontend/src/pages/PersonalProfile.jsx`).

### Texts & Structured Records
- **Active Local JSON Mode (when `DATABASE_URL` is unset):**
  - `backend/data/mock_db.json`: Users, component listings/descriptions, orders, chats, messages (text, JSON `ORDER_CONFIRMATION` cards, image URLs/data URLs), bids, and cached RSS news.
  - `backend/data/eventProposals.json`: Campus event proposals (`backend/services/eventProposalService.js`).
  - `backend/data/problemsData.js`: Static hackathon problem statements.
- **PostgreSQL Mode (when `DATABASE_URL` is set):** Prisma persists the 9 models in `backend/prisma/schema.prisma` to PostgreSQL.
- **Browser `localStorage`:** Cart items, wishlist, demo session (`demo_user_session`), and chat read-receipt timestamps (`chatReadReceipts`).

### How Live Chat Works
1. **Socket Connection:** `frontend/src/services/socketClient.js` connects `socket.io-client` to `VITE_API_URL` passing the Supabase access token (or demo token) in `socket.auth.token`.
2. **Room Membership:** `backend/services/socketService.js` verifies the token via `supabase.auth.getUser(token)` (with demo fallback) and joins the socket to a room named `user.id` (and `'admin'` for admins).
3. **History Loading:** `EngineerChat.jsx` / `Inbox.jsx` fetches `GET /api/chats` and `GET /api/messages/chat/:chatIds` over HTTP (`axios` in `frontend/src/api/client.js`).
4. **Sending Messages:** The frontend `POST`s to `/api/messages` (`backend/controllers/messageController.js`), which verifies chat membership, saves the message via `backend/services/messageService.js` (updating `chat.updatedAt`), and returns HTTP `201`.
5. **Realtime Push:** Immediately after saving, `messageController.js` calls `emitNewMessage(message, receiver_id)` in `socketService.js`, emitting `postgres_changes:messages:INSERT` to both the sender's and receiver's rooms. `frontend/src/services/realtimeService.js` listens for that event across the chat view, inbox, global notifications, and bottom-nav unread badge, deduplicating by `message.id`.
6. **Read Receipts:** Tracked locally in `localStorage` (`chatReadReceipts`) rather than in the backend `Message` table.

---

## 3. System & Service Limits

### Codebase & Architecture Limits
- **Request Body Limit:** `50mb` JSON and URL-encoded cap (`backend/server.js`).
- **Image Compression Cap:** `1280×1280` px at `0.75` quality (`imageCompressor.js`).
- **Presigned URL Expiry:** `3600` seconds / 1 hour (`storageService.js`).
- **Local JSON DB Bottleneck:** `mock_db.json` is rewritten synchronously with `fs.writeFileSync` on every write (`backend/config/prisma.js`), which does not scale under concurrent writes, grows rapidly if base64 images are embedded, and does not survive ephemeral container restarts in cloud hosting.
- **Single-Instance Limit:** Socket.IO has no Redis adapter, `syncedUsers` (`authMiddleware.js`) and `cachedHackathons` (`scraperService.js`) live in process memory, and `node-cron` runs inside the API process—limiting the backend to a single instance.
- **Pre-Production Security Gaps:** `cors({ origin: '*' })` and hardcoded demo-user fallbacks in `authMiddleware.js` and `socketService.js` must be locked down (`CLIENT_URL` + strict JWT rejection) before public campus launch.

### External Provider Free-Tier Limits
- **Supabase (Free Plan — \$0/mo):**
  - 50,000 Monthly Active Users (MAU)
  - 500 MB PostgreSQL storage, 5 GB egress/month, 1 GB file storage
  - **Pauses after 7 consecutive days of inactivity** (no automatic backups on Free; Pro plan is \$25/mo)
- **Cloudflare R2 (Free Tier — \$0/mo):**
  - 10 GB-month storage, 1M Class A ops/month (writes/lists), 10M Class B ops/month (reads), **\$0 egress**
- **Razorpay:** ₹0 monthly fee; standard transaction fees (~2% + GST) only on live online payments (test mode / COD = ₹0).
- **Backend Hosting:** Because of Socket.IO + `node-cron`, serverless platforms (e.g., Vercel Functions) will not keep WebSockets or cron jobs alive; a persistent Node host is required (free tiers like Render sleep after ~15 min idle, dropping WebSockets).

---

## 4. Monthly Maintenance & "Common Roof" Options

### Current / Standard Stack Cost & Maintenance
- **Monthly Cost:** **\$0/month** in local dev or on free tiers; **~\$4–\$7/month (~₹350–₹600/mo)** if deploying the backend on an always-on starter Node instance/VPS.
- **Monthly Checklist:**
  1. **Backups & DB:** Back up `backend/data/mock_db.json` and `eventProposals.json` (while in JSON mode), or monitor Postgres size (<500 MB on Supabase Free) and keep light traffic/health checks so Supabase does not auto-pause after 7 days idle.
  2. **R2 Storage Cleanup:** Ensure `R2_*` env vars are set in production so images do not fall back to base64 in the DB; periodically clean up orphaned R2 objects from deleted listings/events to stay under 10 GB.
  3. **RSS & Scraper Health:** Check logs for `newsService.js` (BBC, NYT, The Verge, India Today) and `scraperService.js` in case external feed URLs change.
  4. **Security & Dependencies:** Run `npm audit` in `frontend/` and `backend/` monthly and rotate `SUPABASE_SERVICE_ROLE_KEY`, `R2_*`, and `RAZORPAY_KEY_SECRET` periodically.
  5. **Pre-Launch Hardening:** Configure `DATABASE_URL`, `R2_*`, and `RAZORPAY_*` keys, restrict CORS to `CLIENT_URL`, and remove `demo_token` fallbacks in `authMiddleware.js` and `socketService.js`.

### "Under One Roof" Comparison

| Approach | Services Used | Monthly Cost | Maintenance Effort | Code Rewrite Needed |
| :--- | :--- | :--- | :--- | :--- |
| **Keep Current Architecture** | Cloudflare Pages + R2, Supabase (Auth + Postgres), 1 Node host (or free tier) | **\$0 – \$5/mo** | Low | **None** (just configure `.env` keys) |
| **All-in-One Cloudflare** | Pages + R2 + D1 (SQLite) + Workers + Cron + Durable Objects (+ Supabase Auth) | **\$5/mo** (Workers Paid plan required for Durable Object WebSockets) | Very low (serverless, no DB pause) | **Major backend rewrite** (Express/Socket.IO/Postgres → Workers/Durable Objects/SQLite) |
| **All-in-One Supabase** | Supabase (Auth + Postgres + 1 GB Storage + Realtime) (+ Edge Functions or Node host) | **\$0/mo** (1 GB storage, 7-day pause) or **\$25/mo** (Pro) | Very low | **Medium** (replace R2 + Socket.IO with Supabase Storage + Realtime) |
| **All-in-One Single VPS** | 1 Ubuntu VPS running Nginx + React build + Node/Express/Socket.IO + Postgres + disk uploads | **\$4 – \$6/mo** (or **\$0** on college VM) | Medium (OS updates, SSL, cron DB + disk backups) | **Minimal** (save uploads to local disk instead of R2) |
