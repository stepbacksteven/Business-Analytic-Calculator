# Business Analytic Calculator

A small-business management and analytics dashboard built with React, TypeScript, Vite, Recharts, and Lucide icons.

## Open the app

https://stepbacksteven.github.io/Business-Analytic-Calculator/

GitHub Actions builds and publishes the app when changes are pushed to main. GitHub Pages must use GitHub Actions as its deployment source.

## Features

- Multiple business workspaces with separate records
- Automatic local browser storage and backup import/export
- Revenue, expenses, profit, and break-even tracking
- Revenue forecast based on the previous 30 calendar days
- Best-customer and best-selling-service rankings
- Customer profiles, lifetime value, and customer notes
- Sales, payment status, services, add-ons, and recurring expenses
- Monthly performance reports and expense category charts
- CSV sales export

## Data storage

This static GitHub Pages version stores data in the browser profile on the current device. It survives refreshes and browser restarts, but it does not create user accounts or sync data between devices. Clearing browser data can remove saved workspaces. Export backups regularly and keep them somewhere safe.

Multi-device access, team accounts, and server-side backups require a backend with authentication and a database.

## Run locally

1. Install Node.js LTS.
2. Run npm install.
3. Run npm run dev.
4. Open the local URL printed by Vite.

## Tech stack

- React and TypeScript
- Vite
- Recharts
- Lucide React
- GitHub Pages deployment
