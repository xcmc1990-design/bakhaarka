# Bakhaarka – Offline Inventory & Sales App

An inventory and point-of-sale web app for small shops, built to keep working **without an internet connection**. The interface is in Somali.

![Dashboard](screenshot-dashboard.png)

## Features

- **Dashboard:** stock value, today's sales and low-stock alerts
- **Point of sale:** cart, payment method, printable receipts and sale reversal
- **Inventory:** categories, SKU, color, size, brand, search, filters and sorting
- **Stock movements:** a history of incoming, outgoing and corrected quantities
- **Reports:** daily, monthly and yearly sales, costs and profit, with CSV export
- **Backup:** export and restore all data as a JSON file

## Screenshots

| Inventory | Reports |
|---|---|
| ![Inventory](screenshot-items.png) | ![Reports](screenshot-reports.png) |

*Screenshots use sample data.*

## Tech stack

- HTML, CSS and vanilla JavaScript, with no frameworks or build step
- Progressive Web App: Web App Manifest and Service Worker for offline use
- `localStorage` for on-device data

## Run locally

```bash
git clone https://github.com/xcmc1990-design/bakhaarka.git
cd bakhaarka
python -m http.server 8000
```

Open <http://localhost:8000>. After the first visit, the app also works offline and can be installed from a supported browser.

## Data and privacy

All data stays in the browser on the user's device; nothing is sent to a server. Clearing browser data deletes it, so export a backup regularly.

## Author

**Abdirahman Abdifatah Mohamed** – [@xcmc1990-design](https://github.com/xcmc1990-design)
