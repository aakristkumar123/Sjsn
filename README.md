# Two-Factor Authentication System Using Password and OTP Verification

A frontend-only 2FA demonstration built with **HTML5, CSS3 and vanilla JavaScript**. No frameworks, no backend.

## Important: educational demo only

This project **teaches the 2FA flow; it is not production-grade security.**

- Users, password hashes and activity are stored in `localStorage`, and the session and OTP live in `sessionStorage`. Anyone can open DevTools and read or edit them, including the generated OTP.
- JavaScript running in the browser can be modified by the user, so every check (password, OTP, expiry, attempt limit, "protected" dashboard) can be bypassed.
- Real authentication needs a **trusted backend**: server-side password hashing, server-generated OTPs stored with an expiry, OTP delivery by email or SMS, rate limiting, and secure session cookies.
- Because there is no email server, the OTP is shown on screen in a clearly labeled **DEMO MODE** box.

## Project structure

```
2FA-Authentication/
├── index.html        Landing page
├── register.html     Registration
├── login.html        Login (first factor) + forgot password
├── verify-otp.html   OTP verification (second factor)
├── dashboard.html    Protected dashboard
├── style.css         Shared styles
├── script.js         All logic (commented)
└── README.md
```

## How to run

**Option 1: open directly.** Double-click `index.html`.

**Option 2: VS Code Live Server.**
1. Open the `2FA-Authentication` folder in VS Code (File > Open Folder).
2. Install the **Live Server** extension (Extensions icon in the left bar, search "Live Server", click Install).
3. Right-click `index.html` and choose **Open with Live Server**.

## Testing the flow

1. Click **Register**, fill in the form, and submit.
2. On **Login**, enter your username or email and password.
3. On the OTP page, read the code in the yellow DEMO MODE box and type it into the six boxes.
4. You land on the dashboard. Use **Log out** to end the session.

Things to try: wrong password, wrong OTP three times (login is cancelled), waiting 60 seconds (code expires, use Resend), opening `dashboard.html` directly without logging in (you are redirected).

## Security features demonstrated

| Feature | Where |
|---|---|
| Password rules (8+ chars, upper/lower, number, symbol) and strength meter | `validatePassword`, `passwordStrength` |
| Password hashing (SHA-256 via Web Crypto) | `hashPassword` |
| Random 6-digit OTP | `generateOTP` (`crypto.getRandomValues`) |
| 60-second OTP expiry | `initVerify` countdown and expiry check |
| Max 3 incorrect OTP attempts | `initVerify` |
| Session management (`sessionStorage`, 10-minute timeout) | `getSession`, `logout` |
| Protected dashboard | `initDashboard` redirect guard |
| Input validation and duplicate checks | `initRegister` |

## Resetting demo data

In DevTools, open **Application > Local Storage** and delete keys starting with `tfa_`, or run `localStorage.clear()` in the console.
