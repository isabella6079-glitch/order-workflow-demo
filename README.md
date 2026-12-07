# Order Workflow Demo

A single-file browser demo that turns incoming store orders into one purchase order per supplier, then lets you preview and download each purchase order as a CSV file.

> **Demo · sample data only.** Every order, store, supplier, product and price in this repository is made up. The demo makes no network requests and sends nothing: its only output is a CSV file saved by your browser.

![Purchase order preview](02-purchase-order-preview.png)

## The problem

A small online seller gets orders from several stores every day. Each order line has to be passed on to the supplier who makes or ships that product. Doing this by hand means:

- sorting order lines by supplier,
- adding up the same product across orders, and
- typing a purchase order for each supplier.

This demo shows that step in software. You pick the orders, and the page groups their lines by supplier. It merges repeated products into one line with the summed quantity, and shows the order numbers each line came from. It then produces a purchase order you can download.

This is a cut-down, standalone version of an internal tool. Everything that tool connects to has been removed. That includes the order system, saved data, other users, and supplier messaging.

## 30-second demo

1. Open `index.html` in a browser.
2. Click **Load sample orders**. Three sample orders appear in step 1, all ticked.
3. Optional: untick **DEMO-1003** to see that only the selected orders are used.
4. Click **Create purchase orders**. Step 3 shows one purchase order per supplier, with quantities, sample unit costs, line amounts, a total and the source order numbers. The used orders change to **PO drafted**.
5. Click **Download DEMO-PO-….csv**. The purchase order is saved as a CSV file that opens in a spreadsheet app.

![Sample orders loaded](01-sample-orders.png)

## How to run

No install, build step, server or account is needed.

- **Simplest:** download or clone this repository and double-click `index.html`. It opens in any current browser, such as Chrome, Edge, Firefox or Safari.
- **Optional, local server:** run the command below in the repository folder, then open http://localhost:8000.

  ```
  python -m http.server 8000
  ```

The page is one HTML file with inline CSS and plain JavaScript. It has no dependencies.

## What is in the CSV

- Header rows: purchase order number, supplier, date, and a "Demo sample data" note.
- One row per product: SKU, product, quantity, unit cost (KRW), amount (KRW), and the source orders.
- A total row.

The file starts with a UTF-8 byte-order mark (BOM), so spreadsheet apps read the text correctly.

## Testing

The flow was tested end to end in headless Microsoft Edge, driven over the Chrome DevTools Protocol. The test checked the following:

- The demo banner is shown.
- Loading creates 3 orders.
- With 2 orders selected, 1 purchase order is created, with a total of ₩38,000.
- With all 3 orders selected, 2 purchase orders are created, grouped by supplier.
- Orders are marked **PO drafted**.
- The CSV downloads, starts with a BOM, and contains the expected lines and total.
- The page made no network requests other than loading the file itself.
- There were no console errors.

The test script is not included in this repository.

## Limitations

- Sample data is built into the page. The demo does not import order files.
- Order status lives in memory only and resets when you reload the page.
- Purchase orders are downloaded only. They are never emailed or sent to a supplier.

## License

Not yet chosen. Add a license before reusing this code.
