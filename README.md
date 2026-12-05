# KL Rail Route Finder

A single-page route planner for the Klang Valley rail network: LRT Kelana Jaya, Ampang and Sri Petaling, MRT Kajang and Putrajaya, KL Monorail, KTM Komuter (both lines), KLIA Ekspres and KLIA Transit.

Pick two stations to compare:

- **Fastest**: riding, walking and average waiting time
- **Fewest changes**
- **Cheapest**: estimated fare per ticket, with an option for the My50 pass

It also lists every interchange (paid link or walk outside the gates) and all stations by line.

## Open it

- Live site: https://it-fadzly.github.io/kl-rail/ (GitHub Pages, from `main`)
- Or open `index.html` in a browser. There is no build step and nothing to install.

## Caveats

Fares and times are modelled estimates, not official prices. Rapid KL and KTM fares are based on distance, and ERL airport fares are approximate. A few interchanges are assumed to need tapping out. Check the Rapid KL, KTMB and KLIA Ekspres fare tables before relying on an exact figure. The LRT Shah Alam line, BRT Sunway and buses are not included.

## Repository setup

Created from `claude-template`, which adds a Claude Code cloud setup in `.claude/` (allowed commands and a SessionStart hook). Secrets go in the cloud environment's settings, never in this repo.
