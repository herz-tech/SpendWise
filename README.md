💰 SpendWise – Personal Finance Tracker

  SpendWise is a full-stack personal finance management application that helps users manage their income, expenses, budgets, and            financial activities through a clean and interactive dashboard.

 🌐 Live Demo:
  https://spend-wise-seven-theta.vercel.app
 
  Features:

- User Authentication: Secure user registration and login.
- Dashboard: View total income, expenses, and account balance.
- Transaction Management: Add, edit, view, and delete transactions.
- Analytics: Track monthly income and expenses with visual representations.
- Budget Management: Create and manage budgets.
- Category Budgets: Monitor spending across different categories.
- Reports: View financial summaries and spending patterns.
- Profile Management: Manage personal account details.
- Dark and Light Mode: Switch between themes.
- Responsive Interface: Access the application across different screen sizes.

 Tech Stack:
 
| React.js - Frontend development |
| Vite - Frontend build tool |
| JavaScript - Application logic |
| HTML5 & CSS3 - Structure and styling |
| Node.js- Backend runtime |
| Express.js - Backend API |
| MongoDB Atlas - Database |
| Mongoose - Database modeling |
| JWT - Authentication |
| Git & GitHub | Version control |
| Vercel - Frontend deployment |
| Render - Backend deployment |

 Installation and Setup:

  1. Clone the repository

```bash
git clone https://github.com/herz-tech/SpendWise.git
```

  2. Set up the frontend

```bash
cd SpendWise/app
npm install
```

Create a `.env` file inside the `app` folder:

```env
VITE_API_URL=http://localhost:5000
```

Start the frontend:

```bash
npm run dev
```

 3. Set up the backend

Open another terminal:

```bash
cd SpendWise/server
npm install
```

Create a `.env` file inside the `server` folder:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Start the backend using the appropriate script in your server's `package.json`.

 4. Open the application

Visit:

```text
http://localhost:5173
```

Environment Variables:

For local development, configure the following environment variables:

Frontend
- `VITE_API_URL` – Backend API URL.

Backend
- `PORT` – Server port.
- `MONGO_URI` – MongoDB Atlas connection string.
- `JWT_SECRET` – Secret used for authentication tokens.

Never upload `.env` files, database credentials, or secret keys to GitHub.

 Deployment

- Frontend deployed using Vercel.
- Backend deployed using Render.
- Database hosted on MongoDB Atlas.

Project Objective

The objective of SpendWise is to make personal financial management easier by providing users with a simple platform to monitor transactions, understand spending habits, and manage budgets effectively.

 Developed By
  Dhanya R

GitHub: [herz-tech](https://github.com/herz-tech)



⭐ If you find this project interesting, feel free to explore the repository!

( NOTE: The current version of SpendWise is primarily optimized for desktop screens. Mobile responsiveness and navigation improvements are planned for a future update. )
