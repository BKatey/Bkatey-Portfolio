# Beautiful People Enterprise (BPE) Inventory Manager

A simple inventory system for a small beverage business. It is one file (`index.html`): open it in Chrome, Edge, Safari or Firefox. There is nothing to install, no account to create, and it works offline.

## What it does
- **Products**: add, edit and delete products, each with an SKU, category, unit, cost and selling price, and a low-stock level.
- **Batches & expiry**: every delivery is recorded as a batch with its batch/lot number, quantity and expiry date.
- **Stock in / out**: record stock received, sold and removed (expired, damaged, used and so on). A full history is kept, and any entry can be undone.
- **No expired sales**: sales automatically use the batch that expires first, and expired batches can't be sold.
- **Alerts**: batches expiring within 30 days (you can change this), expired stock, and low or out-of-stock products all appear on the Dashboard. Desktop notifications are optional.
- **Reminders when the app is closed**: Settings → "Download expiry reminders (.ics)" adds a calendar reminder 30 days before each batch expires, plus one on the expiry date, in Google, Outlook or Apple Calendar.
- **Reports**: received, sold and removed totals for any date range, current stock and its value, products close to expiring, and a waste summary. You can export them to CSV or print them.

## Your data
Data is saved in the browser on the device you use. Use **Settings → Download backup** regularly, and use the backup to move to another computer.
