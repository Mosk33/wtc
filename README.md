# Work Time Calculator PWA

## Run locally
From this folder, run:

    python -m http.server 8000

Then open http://localhost:8000 in Microsoft Edge.

## Install in Edge
Open the hosted app, then use the Install app button or Edge menu > Apps > Install Work Time Calculator.

## Production hosting
Upload all files to the same HTTPS-enabled static host. Opening index.html directly with file:// will not enable the service worker or PWA installation.

## Updating
After changing app files, change CACHE_NAME in service-worker.js (for example to work-time-calculator-v2) so installed copies refresh cleanly.

Visual in this file set was generated with Microsoft Copilot.
