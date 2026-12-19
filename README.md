# receipt-lottery-check

A one-page tool to check a Taiwan uniform-invoice receipt (統一發票) against the September–October 2026 draw (115年 09-10月).

Live page: https://shaoyuc2.github.io/receipt-lottery-check/

How it works: type the last 3 digits and it checks by itself. If they match, it keeps them and asks for the first 5 digits, then shows the exact prize.

Winning numbers come from Taiwan's Ministry of Finance: https://invoice.etax.nat.gov.tw/
This is an unofficial helper. Double-check a big win on the official site.

To update for a new draw, edit the `DRAW` object in `index.html` (between `LOGIC-START` and `LOGIC-END`) and the period text on the page.
