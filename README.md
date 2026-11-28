# QuickTatkal – Indian Railway Ticket Booking Assistant

**QuickTatkal** is a modern, responsive React and Tailwind CSS web application that helps travelers prepare, validate, and organize their Indian Railway ticket booking details (for both **Normal** and **Tatkal** reservations) before opening the official **IRCTC** website to complete login, CAPTCHA, OTP, and payment.

> **Security & Compliance Notice:** QuickTatkal does **not** store IRCTC passwords, automate or bypass IRCTC login, CAPTCHA, OTP, or payment gates, and never generates fake booking confirmations. Final reservations are always completed by the user on `https://www.irctc.co.in/nget/train-search`.

---

## Features

- **Homepage (`Book Your Train Tickets Faster`)**
  - Clean white and navy blue Indian Railway-inspired interface with live IST clock.
  - Two primary entry cards: **Normal Ticket Booking** and **Tatkal Ticket Booking**.
- **Comprehensive Booking Preparation Form**
  - **Journey Details:** Origin & Destination stations (with station code suggestions and one-click Swap), Journey Date, optional Train Number/Name, Travel Class (`Sleeper`, `3AC`, `2AC`, `1AC`, `CC`, `2S`), Quota (`General`, `Tatkal`), and Number of Passengers (enforcing IRCTC limits: max 6 in General, max 4 in Tatkal).
  - **Passenger Details:** Full Name, Age, Gender, and Berth Preference (`No Preference`, `Lower`, `Middle`, `Upper`, `Side Lower`, `Side Upper`).
  - **Contact Details:** 10-digit Indian Mobile Number and Email Address with full validation.
- **Live Booking Rules & Countdowns (IST)**
  - **Tatkal Mode:** Displays Indian Railways Tatkal rules and a live IST countdown to **10:00 AM IST** (AC classes: `1AC`, `2AC`, `3AC`, `CC`) or **11:00 AM IST** (Non-AC classes: `Sleeper`, `2S`), 1 day before the journey date.
  - **Normal Mode:** Calculates 60-day Advance Reservation Period (ARP) availability for the chosen journey date.
- **Review & Official IRCTC Handoff**
  - Review all journey, passenger, and contact details with inline passenger editing.
  - Mandatory confirmation checkbox before clicking **Continue to IRCTC**.
  - Opens `https://www.irctc.co.in/nget/train-search` in a new tab while keeping your prepared details and one-click Copy buttons open in QuickTatkal alongside step-by-step instructions.
- **My Bookings / Saved Details Dashboard**
  - Persists saved preparations in browser `localStorage`.
  - Clearly distinguishes **Prepared / Unconfirmed** preparations from **Booked on IRCTC (User Marked)** tickets.
  - Edit, delete, copy summaries, re-open IRCTC, or manually record PNR/status updates.

---

## Tech Stack

- **React 19** + **Vite**
- **Tailwind CSS v4** (`@tailwindcss/vite`)
- **Lucide React** icons
- **Vitest** for unit testing

---

## Running Locally

### Prerequisites
- **Node.js** v18+ and **npm** installed.

### Steps

1. **Install dependencies:**
   ```bash
   npm install
   ```
   *(On Windows PowerShell if script execution policy blocks `npm`, use `npm.cmd install`.)*

2. **Start the development server:**
   ```bash
   npm run dev
   ```
   Open the local URL printed in the terminal (typically `http://localhost:5173`).

3. **Run automated unit tests:**
   ```bash
   npm test
   ```

4. **Create a production build:**
   ```bash
   npm run build
   ```
   Preview the production build locally with:
   ```bash
   npm run preview
   ```

---

## Project Structure

```text
src/
├── components/
│   ├── BookingForm.jsx          # Journey, Passenger & Contact preparation form
│   ├── Footer.jsx               # Footer with compliance notice
│   ├── HomePage.jsx             # Hero, Normal vs Tatkal options & workflow overview
│   ├── IrctcHandoffPanel.jsx    # Quick-copy details & official IRCTC instructions
│   ├── MyBookingsDashboard.jsx  # Saved preparations & manual status tracker
│   ├── Navbar.jsx               # Responsive navigation bar
│   ├── PassengerCard.jsx        # Reusable passenger input card
│   ├── ReviewBooking.jsx        # Summary, inline passenger edit & Continue to IRCTC
│   ├── TatkalCountdownCard.jsx  # Live IST Tatkal countdown & ARP reminder
│   └── TatkalRulesView.jsx      # Reference guide for Tatkal & Normal rules
├── data/
│   └── railwayData.js           # Stations, classes, quotas, rules & status metadata
├── utils/
│   ├── bookingRules.js          # IST Tatkal & 60-day ARP schedule calculations
│   ├── storage.js               # localStorage persistence & clipboard summary helper
│   ├── validation.js            # Complete form & passenger validation
│   └── __tests__/
│       └── bookingRules.test.js # Unit tests for rules, validation & formatting
├── App.jsx
├── index.css
└── main.jsx
```

---

## Deploying to Netlify or Vercel

### Option A: Deploy to Netlify
1. Push this project to a GitHub, GitLab, or Bitbucket repository (or deploy directly via Netlify CLI).
2. In the **Netlify Dashboard**, click **Add new site → Import an existing project**.
3. Configure build settings:
   - **Build command:** `npm run build`
   - **Publish directory:** `dist`
4. Click **Deploy site**.

*CLI quick deploy:*
```bash
npm install -g netlify-cli
npm run build
netlify deploy --prod --dir=dist
```

### Option B: Deploy to Vercel
1. Push this repository to GitHub/GitLab/Bitbucket.
2. In the **Vercel Dashboard**, click **Add New → Project** and select your repository.
3. Vercel auto-detects **Vite**:
   - **Framework Preset:** `Vite`
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
4. Click **Deploy**.

*CLI quick deploy:*
```bash
npm install -g vercel
vercel --prod
```
