# BUDGE

A budget tracking web app built with React. It allows users to record income and expenses and view their balance as transactions are added or removed.

## Features

- Add transactions with a description and amount.
- Record income using positive amounts and expenses using negative amounts.
- View the current balance, total income, and total expenses.
- Delete individual transactions.
- Manage shared transaction state with React Context and the reducer pattern.

## Tech stack

- React 16
- JavaScript
- HTML and CSS
- Create React App

## Run locally

Make sure Node.js and npm are installed.

```bash
git clone https://github.com/shree1614/BUDGE.git
cd BUDGE
npm install
npm start
```

Open http://localhost:3000 in your browser.

Other available scripts:

- `npm test` — start the test runner.
- `npm run build` — create a production build.

This project uses an older version of Create React App. A compatible Node.js version may be required if installation or build issues occur.

## Current limitations

- Transactions are stored in memory and reset when the page reloads.
- Currency is currently displayed in dollars.
- The app does not include authentication or a backend.

## Possible improvements

- Persist transactions using local storage.
- Add an option to choose the currency.
- Improve input validation and add automated tests.
