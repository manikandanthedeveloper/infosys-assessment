# Customer Rewards Dashboard

A React.js application that calculates and displays customer reward points based on purchase transactions over a three-month period.

---

## Features

- Calculate reward points based on purchase amount.
- Display monthly reward points per customer.
- Display total reward points per customer.
- Display all transactions with calculated reward points.
- Sort tables by customer, date, month, reward points, etc.
- Loading skeletons.
- Error handling with retry support.
- Empty state handling.
- Unit tests for business logic.
- Reusable custom hooks and utility functions.

---

## Reward Calculation

Reward points are calculated using the following rules:

| Purchase Amount |                                   Reward Points |
| --------------- | ----------------------------------------------: |
| $0 - $50        |                                               0 |
| $50 - $100      |               1 point for every dollar over $50 |
| Above $100      | 2 points for every dollar over $100 + 50 points |

Example:

| Purchase | Reward |
| -------- | -----: |
| $40      |      0 |
| $75      |     25 |
| $100     |     50 |
| $120     |     90 |
| $200     |    250 |

Decimal values are rounded down before calculating reward points.

Examples:

```
100.2 -> 50
100.8 -> 50
```

---

## Tech Stack

- React 18
- Create React App (CRA)
- JavaScript (ES6)
- Tailwind CSS
- PropTypes
- serve (for previewing the production build)

---

## Project Structure

```
├── public
│   ├── assets
│   ├── data
|
src
│
├── components
│   ├── common
│   ├── monthlyReward
│   ├── totalRewards
│   ├── transactions
│   ├── widgets
│
├── constants
│
├── hooks
│   ├── useSort.js
│   ├── useTransactions.js
│
├── services
│
├── utils
│   ├── dateFormatter.js
│   ├── rewardCalculator.js
│   ├── rewardAggregator.js
│
├── tests
│
└── App.js
```

---

## Application Architecture

```
Dashboard
      │
      ▼
useTransactions
      │
      ▼
fetchTransactions
      │
      ▼
rewardAggregator
      │
      ├─────────────┐
      ▼             ▼
 Widgets         Tables
```

Business logic is implemented using pure utility functions and separated from UI components.

---

## Sorting

Sorting is implemented using a reusable custom hook.

Supported sorting:

- Customer Name
- Customer Id
- Purchase Date
- Purchase Amount
- Reward Points
- Month / Year

Sorting uses comparator functions to correctly handle:

- Strings
- Numbers
- Dates
- Month + Year combinations

---

## Loading

The application displays skeleton loaders while transactions are being fetched.

---

## Error Handling

Gracefully handles API failures.

Features include:

- Error message
- Retry button
- Loading reset

---

## Empty State

Displays reusable empty-state components whenever no data is available.

---

## Unit Tests

Business logic is covered by unit tests.

Covered scenarios include:

- Reward calculation
- Date formatting
- Reward aggregation
- Monthly grouping
- Total rewards
- Statistics
- Decimal handling

---

## Installation

Clone the repository.

The application uses a local JSON data file from the public folder, so no backend service is required for this assignment.

```bash
git clone <repository-url>
```

Install dependencies.

```bash
npm install
```

Start development server.

```bash
npm start
```

Run tests.

```bash
npm test
```

Build production bundle.

```bash
npm run build
```

Preview production build.

```bash
npm run preview
```

---

## Assumptions

- Reward points are calculated per transaction.
- Decimal purchase amounts are rounded down.
- Customer IDs are unique.
- Data is sorted chronologically.
- Transactions span three consecutive months.
- Rewards are aggregated by customer, month, and year.
- The app currently uses local transaction data from the public data folder rather than a live API.

---

## Future Improvements

- Server-side sorting
- Pagination
- Filtering
- Search
- Export to CSV
- REST API integration
- React Query
- Dark mode
- Accessibility enhancements

---

## Screenshots

### Dashboard

<img width="1272" height="658" alt="Dashboard" src="https://github.com/user-attachments/assets/f406820f-c406-4fa4-b45c-d7b0314ab22d" />


### Monthly Rewards

<img width="1247" height="486" alt="Monthly Reward" src="https://github.com/user-attachments/assets/30498ede-b96f-4bb0-9249-a396e7d5c9b3" />


### Total Rewards

<img width="1256" height="275" alt="Total Rewards" src="https://github.com/user-attachments/assets/ea98fdc3-862a-403a-ae74-cba0c33e1067" />


### Transactions

<img width="463" height="609" alt="Transactions" src="https://github.com/user-attachments/assets/6cbb27c8-dcad-4d91-97db-95ecb9b4dccb" />


### Loading State

<img width="1288" height="675" alt="Loading" src="https://github.com/user-attachments/assets/e06413cb-502e-4169-afb1-12c72e0fb6c1" />


### Empty State

<img width="1254" height="612" alt="Empty state" src="https://github.com/user-attachments/assets/6315b4f0-e612-4ac1-aacf-97bbfb5bdcff" />


### Error State

<img width="1320" height="417" alt="Error" src="https://github.com/user-attachments/assets/711b0da8-e743-4ddd-897c-a90ca21e84dc" />


---

## Author

Manikandan Dhanapal
