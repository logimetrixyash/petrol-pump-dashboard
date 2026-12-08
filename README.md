# Petrol Pump Management Dashboard

A browser-based dashboard for exploring petrol pump sales, purchases, expenses, financial performance, and forecasts. It is built with HTML, CSS, and vanilla JavaScript; no build step or package installation is required.

## Live dashboard

The dashboard is published with GitHub Pages:

<https://logimetrixyash.github.io/petrol-pump-dashboard/>

## Features

- **Dashboard:** summary metrics, sales trends, fuel mix, and payment mix.
- **Day-wise Sales Report:** daily sales details with filters and charts.
- **MIS Report:** expense, fuel purchase/sales, and profit-and-loss reporting.
- **Forecast:** financial and fuel forecasts, model comparisons, and forecast scenarios.
- Download the Excel analytics report or export the current view as CSV.

## Run locally

Serve the repository over HTTP so the browser can load the CSV files and JavaScript modules:

```bash
python3 -m http.server 8080
```

Open <http://localhost:8080> in your browser. The dashboard loads its CSV datasets from `data/`. Chart.js and the Inter font are loaded from external CDNs, so those features require an internet connection.

## Data files

The `data/` directory contains the sales, purchase, and expense source reports, derived summary and forecast CSVs, and the downloadable `Petrol_Pump_Analytics_Report.xlsx` workbook.

## Deployment

GitHub Actions deploys the static site to GitHub Pages on every push to `main`. You can also start a deployment manually from the **Actions** tab using the **Deploy to GitHub Pages** workflow.