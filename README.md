# KL Rail Route Finder

A single-page route planner for the Klang Valley rail network: LRT Kelana Jaya, Ampang and Sri Petaling, MRT Kajang and Putrajaya, KL Monorail, KTM Komuter (both lines), KLIA Ekspres and KLIA Transit.

Pick two stations to compare:

- **Fastest**: riding, walking and average waiting time
- **Fewest changes**
- **Cheapest**: estimated fare per ticket, with an option for the My50 pass

The page has three tabs:

- **Routes**: the planner
- **Interchanges**: every place lines meet (paid link or walk outside the gates, with walking time), searchable and filterable by line
- **Lines**: every line and its stations; tap a station to plan from or to it

## Open it

- Live site: https://it-fadzly.github.io/kl-rail/ (GitHub Pages, from `main`)
- Or open `index.html` in a browser. There is no build step and nothing to install.

## Languages

Choose from the menu at the top. 16 languages: English, Bahasa Melayu, 中文 (华语), 廣東話 (Cantonese), தமிழ், Bahasa Indonesia, বাংলা (Bengali), ไทย (Thai), Filipino, Tiếng Việt, 日本語, العربية (Arabic, right to left), Русский, Français, ខ្មែរ (Khmer) and ລາວ (Lao).

The app starts in the phone's language when it is one of these and remembers the choice. Station and line names stay as officially signed. Fonts for Bengali, Thai, Khmer, Lao, Arabic and Tamil load from Google Fonts only when that language is chosen.

All text lives in `i18n.js`. Every language must have the same keys as `en`, with the same `{placeholders}` and HTML tags. The translations have not yet been reviewed by native speakers.

## On your phone

The page works at any width, and you can add it to your home screen (Android: browser menu, then Install app or Add to Home screen; iPhone: Share, then Add to Home Screen). It opens full screen like an app.

## Support (tip)

The app is free. Users can tip RM 1, RM 5, RM 10 or any other amount (RM 1 to RM 500).

To switch it on, set `PAY_URL` near the top of the script in `index.html` to your payment page (ToyyibPay, Billplz, Stripe Payment Link, etc.). If your provider accepts the amount in the link, put `{amount}` where it goes (it is filled in as e.g. `5.00`). If not, the page tells the user which amount to enter. ### Touch 'n Go / DuitNow QR

To take tips by QR, save your DuitNow QR image (in Touch 'n Go eWallet: open the Receive or Transfer page and save your QR) into this folder as `tip-qr.png`, then set `PAY_QR='tip-qr.png'` in `index.html`. The page shows the QR with the chosen amount and steps for paying from the same phone. Users can scan it with Touch 'n Go eWallet or any Malaysian banking app.

The tip section stays hidden while both `PAY_URL` and `PAY_QR` are empty. If both are set, the QR comes first and the link shows as "Or pay online".

## Weekly data check

A scheduled task checks official Rapid KL, KTMB and ERL sources every week for new stations, line changes and fare changes. It updates the data in `index.html` and `DATA_CHECKED`, which the page shows in its footer.

## Caveats

Fares and times are modelled estimates, not official prices. Rapid KL and KTM fares are based on distance, and ERL airport fares are approximate. A few interchanges are assumed to need tapping out. Check the Rapid KL, KTMB and KLIA Ekspres fare tables before relying on an exact figure. The LRT Shah Alam line, BRT Sunway and buses are not included.

## Repository setup

Created from `claude-template`, which adds a Claude Code cloud setup in `.claude/` (allowed commands and a SessionStart hook). Secrets go in the cloud environment's settings, never in this repo.
