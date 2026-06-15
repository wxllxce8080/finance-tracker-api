#  Finance Tracker API

A RESTful API with a live dashboard for managing personal finances, built with Node.js, Express, and MySQL.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=flat&logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

##  Features
- Full CRUD REST API for financial transactions
- Real-time dashboard with income, expense & balance summary
- MySQL database with Sequelize ORM
- MVC architecture (Models, Controllers, Routes)
- Environment-based configuration with dotenv
- CORS enabled for frontend integration

##  API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/health` | API health check |
| GET | `/api/transactions` | Get all transactions |
| GET | `/api/transactions/:id` | Get single transaction |
| POST | `/api/transactions` | Create transaction |
| PUT | `/api/transactions/:id` | Update transaction |
| DELETE | `/api/transactions/:id` | Delete transaction |
| GET | `/api/transactions/summary` | Get income/expense summary |

##  Tech Stack
- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MySQL
- **ORM:** Sequelize
- **Frontend:** Vanilla JavaScript, HTML5, CSS3

##  Setup & Installation

```bash
# Clone the repo
git clone https://github.com/wxllxce8080/finance-tracker-api.git
cd finance-tracker-api

# Install dependencies
npm install

# Create .env file
cp .env.example .env
# Add your MySQL credentials to .env

# Run development server
npm run dev
```

##  Environment Variables
PORT=5000

DB_HOST=localhost

DB_USER=root

DB_PASSWORD=

DB_NAME=finance_tracker



##  Author:
**Bruno Brandon** — [GitHub](https://github.com/wxllxce8080) | [LinkedIn](#)
