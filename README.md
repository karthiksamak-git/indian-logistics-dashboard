<picture><img src=".github/cover.svg" width="100%" alt="Indian logistics"></picture>

**Indian Logistics** is a browser dashboard for exploring routes, carrier activity, delivery status and shipment values across India. The dashboard generates a sample of 50 shipments in JavaScript.

[Shipment table](screenshots/shipments.png) · [Analytics](screenshots/analytics.png) · [Dark theme](screenshots/darkmode.png) · [Data and rendering](script.js)

![Indian logistics dashboard](screenshots/dashboard.png)

## Run locally

Serve the project root with Python 3. The application uses plain HTML, CSS and JavaScript.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/`. The page loads Chart.js and Phosphor icons from CDNs. If the charts are blank, check that the browser can reach those dependencies.

## Explore the data

1. Start on the overview and compare shipment counts across statuses.
2. Inspect an origin, destination and carrier in the shipments view.
3. Open analytics, then export a CSV and compare a tracking ID against the table before the dataset refreshes.
4. Switch the theme and reload. The theme preference persists locally while the simulated shipments may change.

## Data sources

| Data | Origin |
| --- | --- |
| Routes, cargo, carriers and tracking IDs | Browser-generated examples in [script.js](script.js) |
| Weather and exchange rates | External requests with fallback values when unavailable |
| Theme | Local storage, [variables](styles/variables.css) and [layout styles](styles/main.css) |

The shipment values are suitable for demonstrating filters and visualizations. They do not represent a live fleet or an operational ledger.
