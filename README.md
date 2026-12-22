# Anuwave Class (Vercel Ready)

Unified **Admin / Teacher** and **Student** portal for **Dance & Wellness Spa School**, ready to upload to GitHub and deploy on **Vercel** with zero build config.

## Files

- `index.html` — Unified Admin / Teacher + Student Portal (Leave Requests, Fees Pending default, exact-amount verified Razorpay Checkout)
- `api/create-order.js` — Serverless function `POST /api/create-order` (locks exact fee amount, e.g., `₹1` = `100` paise)
- `api/verify-payment.js` — Serverless function `POST /api/verify-payment` (HMAC-SHA256 signature verification)
- `manifest.webmanifest`, `icon.svg`, `sw.js` — PWA files
- `package.json` — Project metadata (zero dependencies)

## Deploy on Vercel (from GitHub)

1. Unzip and upload all contents (`index.html`, `api/`, `manifest.webmanifest`, `icon.svg`, `sw.js`, `package.json`, `README.md`, `.gitignore`) directly to the **root** of your GitHub repository.
2. Go to **vercel.com → Add New → Project** and import your GitHub repository.
   - Leave **Framework Preset** as **Other**, and leave Build Command / Output Directory empty.
3. Expand **Environment Variables** and add:
   - `RAZORPAY_KEY_ID` (`rzp_test_...` for testing or `rzp_live_...` for live)
   - `RAZORPAY_KEY_SECRET` (your Razorpay Key Secret — never commit it to GitHub)
4. Click **Deploy**.

## Default Logins

- **Admin / Teacher:** `ANUHYA` or `BHANU` — Password: `Anuwave2007` (usernames case-insensitive; password case-sensitive)
- **Student:** Registered 10-digit Phone Number + Password created in Admin **Students** tab
