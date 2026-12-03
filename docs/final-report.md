# Brewshift — Final Report

**Course:** SOEN 287 — Web Programming, Fall 2026  
**Author:** Minh Nhat Tran (GitHub: binn1p), solo project  
**Repository:** https://github.com/binn1p/Brewshift  
**Live application:** https://brewshift.onrender.com (health check: `/api/health`)  
**Development period:** October 1 – October 31, 2026

---

## 1. Overview

Small cafés usually take pickup orders by phone or at the counter and track staff hours on paper. **Brewshift** replaces both with one web application:

- **Customers** browse the menu, customize drinks, and order for pickup. No account is needed (name and phone are enough); they receive an order code and a confirmation page whose status updates live (Received → Being made → Ready).
- **Staff** clock in and out with a personal 6-digit PIN on a shared counter iPad, see their own hours and shifts, take walk-in orders at the counter, and work through the order queue.
- **The owner/manager** approves staff, manages the menu, shifts and shop settings, reads sales reports, corrects punches, and exports orders and hours as CSV.

Brewshift is a **generic product**: each café runs its own deployment, with its name, hours, address and taxes read from `config/shop.json`. The deployment demonstrated for the course is a Vietnamese coffee shop named **minh**, in Montreal.

The full requirements (40 functional and 18 non-functional, prioritized with MoSCoW) are in `docs/requirements-spec.md`, which was kept up to date through 11 revisions as the scope changed.

---

## 2. Features

### 2.1 Customer side (English / French)

| Feature | Details |
|---|---|
| Home page | Loading screen with falling coffee beans; bento grid of photo tiles (menu, seasonal drink, promotion, about) with interlocking L-shaped tiles cut with a computed CSS `clip-path`. |
| Menu | "Canvas" layout of cut-out drink photos; zig-zag list on phones. Sold-out and hidden drinks follow the owner's settings. |
| Drink window | Photo, ingredients and story; choose milk, sugar %, ice %, a note and quantity. |
| Bag | Draggable coffee-bean button on every page; edit lines, 2-for-1 promotion, GST 5% + QST 9.975%, required pickup name and 10-digit phone, optional pickup time. |
| Checkout | Pay at pickup (default) or online by card through **Stripe Checkout in test mode**. The server recomputes every price; the browser's totals are never trusted. |
| Confirmation | Random order code and a status that refreshes automatically. |
| Members (optional) | Sign up / log in, earn points per drink, see current orders and history. Guests can still order. |
| Language | EN / FR switch on every page (Québec formats: 6,00 $, TPS/TVQ, 14 h). |

### 2.2 Staff side (English / French / Vietnamese)

| Feature | Details |
|---|---|
| Kiosk | Live clock, on-screen keypad for the 6-digit code (the iPad keyboard never opens), a daily A/B "weird question" poll. Pending staff are told they are awaiting approval. |
| Hub | After the code: Clock in/out, Take an order, Orders, and Manager (managers only). Returns to the kiosk after inactivity. |
| Staff page | Clock in/out with **server time**, week view of hours worked vs. scheduled, next shifts, CSV download and print. Shows only the signed-in person's data. |
| Counter orders (POS) | Same menu and drink window; customer name, cash (register-style keypad with change), card, or a Stripe QR code; member lookup and points; printable 72 mm receipt. |
| Order queue | Online and counter orders together, sorted by pickup time; Start → Ready → Finish; late orders flagged; unpaid "pay at pickup" orders collect payment before they can be finished; every change logged with who made it. |

### 2.3 Manager side

Dashboard with **Sales** (day/week/month totals, chart by hour or day, top drinks, CSV report), **Order log** (status filter, edits and deletes with a full change history), **Menu** (add/edit drinks, photos, prices, sold out, hidden), **Shifts** (weekly grid built from opening hours, availability and weekly hour-limit warnings, copy last week, payroll CSV from real punches), **Employees** (approve, deactivate, roles, availability; limits of 24 h for international students, 30 h part-time, 40 h full-time), **Photos**, **Stock**, and **Settings** (shop info, hours, taxes, points, kiosk questions, seasonal tiles).

---

## 3. Architecture and technology

```
 Browser (customer, staff, manager, kiosk)
        │  HTML / CSS / vanilla JavaScript from public/
        │  fetch('/api/...')  ⇄  JSON
        ▼
 Express server (src/)
   ├─ routes/       orders, payments, queue, auth, kiosk, punches, shifts, customers, admin, staff
   ├─ middleware/   requireLogin, requireRole
   └─ lib/          storage, business rules, CSV, uploads, Stripe
        ▼
 data/*.json  +  config/shop.json
```

| Layer | Choice | Why |
|---|---|---|
| Front end | Plain HTML, CSS, JavaScript (20 pages) | Course requirement; no framework needed at this size. |
| Back end | Node.js + Express 5 | Course requirement; small, well documented. |
| Storage | JSON files in `data/` | Course constraint (no SQL). Every write goes to a temporary file that is then renamed over the real one (**atomic write**), so a crash never leaves a half-written file. |
| Authentication | `express-session` + `bcrypt` | Passwords and PINs are stored only as bcrypt hashes. |
| Payments | Stripe Checkout (test mode, optional) | Card numbers never touch our server; without a Stripe key the app still works with pay-at-pickup. |
| QR codes | `qrcode` package, drawn on our server | No order data is sent to a third-party QR service. |
| Hosting | Render (`npm install`, `npm start`) | Free Node hosting with environment variables. |

About 12,900 lines of HTML, CSS and JavaScript in `src/` and `public/`.

---

## 4. Data model

All data lives in JSON files in `data/`, each holding an array of records. The server is the only thing that reads or writes them, through `readJson` / `writeJson` in `src/lib/storage.js` (atomic writes). Money is stored in **cents** (integers) to avoid rounding errors. Real data files are in `.gitignore`; only the starting `menu.json` is committed.

| File | One record | Links |
|---|---|---|
| `menu.json` | `id`, `name {en, fr}`, `viName`, `price`, `tag`, `promo {buy, pay}`, `recipe {milk, sugar, ice}`, `ingredients`, `story`, `available`, `soldOut {until}` | — |
| `users.json` (staff + owner) | `id`, `name`, `email`, `passwordHash`, `pinHash`, `role` (staff / manager / owner), `status` (pending / approved / inactive), `createdAt` | — |
| `customers.json` (members) | `id`, `name`, `email`, `phone` (unique), `passwordHash`, `promos`, `points`, `createdAt` | — |
| `orders.json` | `id`, `code` (random), `customerName`, `phone`, `items [{menuItemId, name, quantity, options, unitPriceCents, lineCents}]`, `subtotalCents`, `taxes [{label, cents}]`, `totalCents`, `note`, `pickupTime`, `status` (received … picked_up, cancelled, deleted), `source` (online / counter), `payment`, `createdAt`, `history [{by, at, before, after}]` | `customerId` → customers, `takenBy` → users |
| `punches.json` | `id`, `type` (in / out), `at` (server time), `correctedBy`, `originalAt` | `userId` → users |
| `shifts.json` | `id`, `date` (YYYY-MM-DD), `start`, `end` (HH:MM) | `userId` → users |
| `settings.json`, `home.json`, `stock.json`, `photos.json` | Shop settings, home tiles, stock levels, photo library | — |

Shop identity (name, address, hours, time zone, tax rates) is in `config/shop.json`, so the same code can run another café.

---

## 5. Security self-review

**Where untrusted input enters:** every request body, URL parameter and query string sent to `/api/...` — order forms (name, phone, note, drink options, quantities, pickup time), sign-up and login forms, the kiosk PIN, manager forms (menu, employees, shifts, settings), uploaded photos, and the return from Stripe (`sessionId`). The browser is treated as untrusted: anything it sends could have been edited in DevTools.

| Concern | How it is handled |
|---|---|
| Input validation | Every route validates on the server: required fields, types, lengths, allowed values (e.g. phone = 10 digits, quantity a whole number in range, payment only `cash` / `card`, pickup time today, ≥ 5 min ahead and before closing). Invalid input gets `400` with a message per field. Browser checks are only for convenience. |
| Cross-site scripting (XSS) | Text typed by users (names, notes, menu text) is put on the page with `textContent` (or escaped), never parsed as HTML. A note of `<script>alert(1)</script>` shows as plain text. |
| Authorization (per-user access) | `requireLogin` and `requireRole` on every private route. Staff only get their own punches, hours and shifts; asking for another person's returns **403**. Only managers can edit or delete orders, plan shifts or approve staff. Pending staff cannot clock in. Members only see their own orders. |
| Authentication | Passwords and PINs stored as **bcrypt** hashes. Sessions via `express-session`, cookie `httpOnly`, `sameSite=lax`, `secure` in production. |
| Guessing orders | Order codes are random, and the public status lookup shows no phone number. |
| Secrets | `SESSION_SECRET`, owner credentials and `STRIPE_SECRET_KEY` come from environment variables; `.env` is in `.gitignore`. No stack traces in production; the `/dev` page is off when `NODE_ENV=production`. |

**One attack specifically defended against — price tampering.** An attacker opens DevTools and changes a drink's price to $0.01 (or sends a negative quantity) before checking out. The server ignores every price and total sent by the browser: it looks up each drink in `data/menu.json`, checks the quantity and options, and recomputes subtotal, promo, GST/QST and total itself (`src/lib/orders.js`). The stored order and the Stripe charge always use the server's total. This is covered by automated tests.

---

## 6. Testing

- **Automated tests:** 141 tests in 15 files, run with Node's built-in test runner (`npm test`). Each test file uses its own temporary data folder, so real data is never touched. All 141 pass. They cover order pricing and validation, order codes, registration/approval, PIN login, clock in/out, role checks (403s), the queue, CSV exports, shifts, member points and payments.
- **Manual test cases:** about 90 cases in `docs/test-cases.md`, used against the live Render site.
- **Bugs found on the live site and fixed:** the kiosk's wrong-code message never appeared (undefined variable); logging in as one role signed the other one out (the session was being replaced instead of extended); the shift roster listed the owner as staff; an old "Fall special" label stayed on a drink after the seasonal choice moved to Settings; Stripe's API stopped accepting `payment_method_types`.

---

## 7. Deployment

The app runs on Render at https://brewshift.onrender.com. Build command `npm install`, start command `npm start`, with `NODE_ENV=production`, `SESSION_SECRET` and the `OWNER_*` variables set in the Render dashboard. The owner account is created from those variables at the first start; a one-time `RESET_OWNER` option replaces the owner's PIN and password if they are lost.

---

## 8. Limitations and future work

1. **Data does not survive a redeploy on Render's free plan.** Without a paid persistent disk (`DATA_DIR`), JSON files are reset when the service redeploys. A real café would need the disk or a database.
2. **No Stripe webhook.** A card-paid order is saved when a browser confirms the payment. If the customer closes the tab right after paying, Stripe is paid but no order is saved. Fix: handle `checkout.session.completed` server-side.
3. **Counter QR payments skip member points.**
4. **No refunds, no real receipt printer** (printing uses `window.print()` with a 72 mm layout), and staff schedules are "texted" through an `sms:` link rather than a real SMS service.
5. **Customer pages are EN/FR only;** Vietnamese is offered on the staff and manager side.

---

## 9. AI collaboration

I used Claude Code (Anthropic) throughout the project as a tutor and pair programmer. It explained each step in Vietnamese, wrote much of the code from my sketches and instructions, and committed only after I approved each commit. Every use is logged in `docs/project-journal.md` (18 entries). Four representative examples, including one where the AI's design was wrong and I changed it:

| # | Date | What I asked | What the AI gave me | What I kept, changed or rejected, and why |
|---|---|---|---|---|
| 1 | Oct 1 | Turn my proposal and the course brief into requirements and a 4-week plan. | A requirements spec with priorities and a weekly plan. | I kept the plan that was generated but change the timeframe to be more suitable to my pace |
| 2 | Oct 3 | Build the home page from my hand-drawn sketch, with an L-shaped seasonal tile made of one photo with rounded corners. | CSS Grid layout and JavaScript that computes a rounded L `clip-path` from the grid sizes. | Change the suggested list page format to a grid-box vibe page |
| 3 | Oct 4 | Turn my canvas sketch into a menu page using drink photos with the backgrounds removed. | A macOS Vision script to cut out the drinks; a page placing them at chosen spots; a phone layout. | Kept the complex grids format on larger screen, but change to simple blocks when reduced to smaller ones |
| 4 | Oct 4 | Build the staff kiosk from my sketch: a 6-digit employee code entered on the shared counter iPad. | A kiosk page where the six code boxes were normal text inputs, so the code was **typed in** and the iPad's keyboard popped up over the screen. | The AI was wrong to let the PIN be typed in. I changed it so the boxes cannot be typed into: they only display the masked digits, and the code is entered with an on-screen 0–9 keypad. |

**Honest assessment:** The front end is the part in which I would be more confident to implement changes myself, I find it more challenging when it comes to the back end part with more complex and new concepts. After this project, I gain more experience with implementation and software engineering process for later projects.

---

## 10. Reflection

- **What went well:** The front-end part of the development process was more understandable and easy to execute.
- **What was hardest:** The back-end part of the development process started to introduce new concepts so it was harder to keep track with the implementation.
- **What I learned:** The expectation, requirement and development for at least this type of webpage, handling back-end implementation.
- **What I would do differently:** Setting up a more detailed plan, setting up a more efficient version controls architecture so the development is easier to implement

---

## Appendix — Running locally

```zsh
npm install
cp .env.example .env     # fill in real values
npm run seed             # optional demo staff: Linh 123456, Bao 246810 (approved), Mai 111222 (pending)
npm start                # http://localhost:3000
npm test                 # 141 automated tests
```

Photo credits: `public/images/backgrounds/CREDITS.md` and `public/images/menu/CREDITS.md` (Unsplash).
