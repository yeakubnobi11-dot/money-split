# Money Split

A small static Progressive Web App for planning paycheck allocations. It has no banking connection and does not move money.

## Run locally

Open this folder with a local static web server (service workers require `localhost` or HTTPS). For example, if Python is installed, run `python -m http.server 8000` from this folder and open `http://localhost:8000`.

## Publish

Upload the contents of this folder to any static web host that serves HTTPS. The manifest and service worker enable installation and offline loading. On iPhone, open the HTTPS site in Safari, tap Share, then **Add to Home Screen**. Browser storage is local to that browser/device; clearing site data removes the saved setup.

## Defaults

The initial percentages are 25% Stocks & Investments, 35% Savings, 15% Personal Spending, and 25% Reselling Business. New categories start at 0%, so adding one never silently changes your existing percentages.
