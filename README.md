# TCG Pricer

A Chrome extension for TCGPlayer sellers that matches all your listings to the current market price in a single click — no manual edits, no spreadsheets.

## How it works

Open your TCGPlayer admin pricing page and hit **⇄ Match Prices**. The extension reads your saved settings and updates every listing in one shot — changes register exactly as if you'd typed them by hand.

Two pricing modes are available via the Settings modal:

- **Adjust Price** — sets each listing to `max(floor, market × (1 + %/100))`. Use the floor to cap the downside and the percentage to stay a fixed margin above market.
- **Match Market** — sets each listing exactly to the current market price with no adjustment.

## Features

- **One-click pricing** — updates all listings instantly
- **Adjust Price mode** — floor price protection plus optional % markup above market
- **Match Market mode** — pin listings exactly to market price
- **Persistent settings** — mode, floor, and percentage are saved locally and restored on every visit

## Usage

1. Navigate to your TCGPlayer admin pricing page (`store.tcgplayer.com/admin/pricing*`)
2. Two buttons appear in the bottom-right corner:
   - **⇄ Match Prices** — applies your saved pricing settings to all listings
   - **⚙** — opens Settings to configure mode, floor price, and % above market

## Installation

1. Clone or download this repo
2. Go to `chrome://extensions`
3. Enable **Developer mode**
4. Click **Load unpacked** and select the project folder
5. Reload any open TCGPlayer pricing tabs

## Files

| File | Purpose |
|------|---------|
| `manifest.json` | Extension config and content script registration |
| `content.js` | Button UI, settings modal, and price-matching logic |
| `popup.html/js/css` | Card lookup popup (separate feature) |
