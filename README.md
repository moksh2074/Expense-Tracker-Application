# Expense Tracker Application

A full-stack MERN (MongoDB, Express, React, Node.js) Expense Tracker application for managing personal income and expenses, tracking net balance, and visualizing cash flow trends with interactive charts.

---

## Features

- **User Authentication:** Register and log in with password hashing (`bcrypt`) and route protection.
- **Dashboard Overview:** Displays Total Income, Total Expenses, Net Balance (₹), Min/Max salary & expense summaries, and recent transaction history.
- **Interactive Analytics:** Line chart comparing income and expense trends over time using `chart.js` and `react-chartjs-2`.
- **Income & Expense Management:** Dedicated views to add, categorize, view, and delete income and expense entries with date selection.
- **Responsive Glassmorphic UI:** Styled with `styled-components` and an animated background orb.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, React Router v6, Styled Components, Axios, Chart.js (`react-chartjs-2`), React Datepicker, Moment.js |
| **Backend** | Node.js, Express.js, Mongoose (MongoDB), bcrypt, JSON Web Tokens (`jsonwebtoken`), CORS, dotenv |

---

## Project Architecture & Components

```text
Expense Tracker Application/
├── backend/
│   ├── controllers/
│   │   ├── expense.js          # Business logic for adding, fetching, and deleting expenses
│   │   └── income.js           # Business logic for adding, fetching, and deleting incomes
│   ├── db/
│   │   └── db.js               # MongoDB connection helper
│   ├── models/
│   │   ├── ExpenseModel.js     # Mongoose schema for Expense transactions
│   │   ├── IncomeModel.js      # Mongoose schema for Income transactions
│   │   └── User.js             # Mongoose schema for registered users
│   ├── routes/
│   │   ├── login.js            # POST /api/v1/login
│   │   ├── register.js         # POST /api/v1/register
│   │   └── transactions.js     # Income & Expense CRUD routes under /api/v1
│   ├── .env.example            # Template for required environment variables
│   ├── app.js                  # Express app entry point, middleware, and route loader
│   └── package.json
│
└── frontend/
    ├── public/
    └── src/
        ├── Components/
        │   ├── Auth/           # Login.js & Register.js authentication forms
        │   ├── Button/         # Reusable styled Button component
        │   ├── Chart/          # Line chart visualizing income vs. expenses
        │   ├── Dashboard/      # Main overview: totals, balance, min/max stats, chart & history
        │   ├── Expenses/       # Expenses.js & ExpenseForm.js for expense management
        │   ├── Form/           # Form.js for adding income entries
        │   ├── Income/         # Income.js for viewing and managing incomes
        │   ├── IncomeItem/     # Reusable transaction card component
        │   ├── Navigation/     # Sidebar navigation menu
        │   └── Orb/            # Animated background orb effect
        ├── History/
        │   └── History.js      # Displays the 3 most recent transactions
        ├── context/
        │   └── globalContext.js # Global state (auth, incomes, expenses, totals, API calls)
        ├── styles/             # GlobalStyle.js and Layouts.js
        ├── utils/              # dateFormat.js, Icons.js, menuItems.js, useWindowSize.js
        ├── App.js              # Router & authenticated application shell
        └── index.js
```

---

## API Endpoints

Base URL: `http://localhost:5000/api/v1`

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/register` | Register a new user (`name`, `username`, `password`) |
| `POST` | `/login` | Authenticate an existing user |
| `POST` | `/add-income` | Add a new income record |
| `GET` | `/get-incomes` | Retrieve all income records |
| `DELETE` | `/delete-income/:id` | Delete an income record by ID |
| `POST` | `/add-expense` | Add a new expense record |
| `GET` | `/get-expenses` | Retrieve all expense records |
| `DELETE` | `/delete-expense/:id` | Delete an expense record by ID |

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v16+ recommended) and npm
- A [MongoDB](https://www.mongodb.com/) database (local instance or MongoDB Atlas)

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd "Expense Tracker Application"
```

### 2. Configure & Start the Backend

```bash
cd backend
npm install
```

Create a `.env` file inside `backend/` (you can copy `backend/.env.example`) and set your variables:

```env
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PORT=5000
```

Start the backend server:

```bash
npm start
nodemon
```

The API server will run on `http://localhost:5000`.

### 3. Configure & Start the Frontend

Open a new terminal in the project root:

```bash
cd frontend
npm install
npm start
```

The React app will open at `http://localhost:3000`.

---

## Security Notes

- Never commit `backend/.env` or `node_modules/` to version control.
- Always use `backend/.env.example` with placeholder values when sharing environment requirements.
