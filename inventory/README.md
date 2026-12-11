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

## Barcode scanning
Click **📷 Scan barcode** (top right, on the Dashboard, or on the Products tab) and hold the barcode up to your laptop's webcam. Allow camera access the first time.
- **Known product:** you see its stock and next expiry date, with buttons to receive, sell or remove stock.
- **New product:** the app looks up the name online (Open Food Facts, a free product database), then fills in the new-product form and the receive form for you.
- **Ordinary barcodes** (EAN/UPC, the ones on bottles and cans) only identify the product. They do **not** contain the expiry date or batch number, so type those in from the pack.
- **GS1 case labels** (square 2D DataMatrix or GS1-128 codes on cases from distributors) often do include the batch number, expiry date and quantity, and the app fills those in automatically.
- **No webcam, or prefer a handheld scanner?** Type the number into the scan window, or use a USB barcode scanner. They work like a keyboard.
- A bottle and its case can have different barcodes. Add both to the product, separated by a comma, or use **Link** when scanning.
- Online lookup can be turned off in Settings. When it's off, nothing leaves your computer.

## Your data
Data is saved in the browser on the device you use. Use **Settings → Download backup** regularly, and use the backup to move to another computer.
