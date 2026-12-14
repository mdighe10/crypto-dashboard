# Crypto Portfolio dashboard

A single-page crypto portfolio tracker: live prices (Binance + CoinGecko), profit and loss per coin and exchange, charts, and an add-trade form.

Trades are not stored in this repository. The page loads them from the owner's own Google Sheet through a small Apps Script web app, and only after the sheet link and key are entered on a device. Without them the page shows a locked screen.

Every push to `main` republishes the site with GitHub Pages (see `.github/workflows/pages.yml`).
