# Business Analytic Calculator

A responsive small-business analytics dashboard built with React, TypeScript, Vite, Recharts, and Lucide icons.

## Open the app

Once GitHub Pages finishes its first deployment, open:

https://stepbacksteven.github.io/Business-Analytic-Calculator/

In Chrome, click the install icon in the address bar, or open the three-dot menu and choose **Cast, save, and share > Install page as app** (the wording may vary). The app will then open in its own desktop window.

On the first setup only, open the repository's **Settings > Pages** page and set **Build and deployment > Source** to **GitHub Actions**. The included workflow builds and publishes the app automatically whenever you push changes to the main branch.

## Run locally

1. Install Node.js LTS.
2. Open this folder in a terminal.
3. Run `npm install`.
4. Run `npm run dev`.
5. Open the local URL printed by Vite.

## Tech stack

- React and TypeScript
- Vite
- Recharts
- Lucide React
- GitHub Pages deployment

The app starts with a business setup screen. Enter your business details to create a workspace. Information currently stays in the active browser session and clears when the page refreshes or closes. The app does not yet include persistent storage, user accounts, cloud sync, a database, or payment processing.
