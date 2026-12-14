# Load Option Generator

A free single-page tool for US truck dispatchers to create a load option in seconds and send it as copy-paste text or a PNG ticket image.

Live: https://load-option.vercel.app

## What it does

- Compact form: truck/equipment type, trailer length, broker, weight, commodity (presets or custom), pickup and drop-off date/time windows, loaded miles, deadhead, rate per mile and total rate
- Pickup and drop-off each have a single **By ZIP / By city name** toggle; ZIP auto-fills city & state (free Zippopotam API, no key needed), and choosing a city fills its ZIP
- Loaded miles auto-calculated as road miles between the two ZIPs (free OSRM routing)
- Rate per mile ↔ total rate auto-calculates both ways
- Presented pickup: pick a nearby city within 100 miles of the real pickup ZIP (nearest first, searchable) — that city shows as the pickup and its distance becomes the deadhead
- Copy text in plain dispatcher format: `LOAD OPTION` header, location-pin Pickup/Drop-off blocks with dates, then weight, commodity, miles, rate and broker lines (empty fields omitted, no asterisk markup)
- Ticket preview with matching location pins; **Copy image** puts the ticket PNG on the clipboard, with PNG download as backup
- Save loads in the browser (local storage) with reuse/delete — no account, no server, no database

## Usage

Open `index.html` in any browser, or deploy the single file to any static host (Vercel, Netlify, GitHub Pages).

No build step, no dependencies, no paid APIs.
