# Expense Tracker Application

## Overview

The Expense Tracker is a full-stack web application developed to help users manage their daily expenses in a simple and efficient way. The application allows users to add, update, delete, and view expense records with details such as title, amount, category, and date.

This project demonstrates the integration of a React frontend with a Node.js and Express backend, connected to a MongoDB Atlas database. It is deployed using modern cloud platforms, making it accessible from anywhere.

---

## Live Application

Frontend (Vercel):  
https://expense-tracker-frontend-five-roan.vercel.app/

Backend API (Render):  
https://expense-tracker-backend-48gf.onrender.com/api/expenses

---

## Project Description

The application provides a user-friendly interface where users can keep track of their spending. Each expense entry includes relevant information such as the expense title, amount, category, and date.

The frontend communicates with the backend through RESTful APIs. The backend handles all business logic and database operations, while MongoDB Atlas stores the data securely in the cloud.

The project is structured in a modular way, separating frontend and backend code to ensure scalability and maintainability.

---

## Key Features

- Add new expenses
- Edit existing expenses
- Delete expenses
- View all expenses
- Responsive and clean user interface
- Cloud-based database integration

---

## Technology Stack

### Frontend
- React
- Axios
- React Router
- CSS

### Backend
- Node.js
- Express.js
- MongoDB Atlas
- Mongoose

### Deployment
- Vercel (Frontend)
- Render (Backend)

---

## Application Architecture

The application follows a client-server architecture:

- The React frontend handles the user interface and sends HTTP requests.
- The Express backend processes these requests and performs CRUD operations.
- MongoDB Atlas stores the expense data.

---

## API Endpoints

- GET /api/expenses  
  Retrieve all expenses

- POST /api/expenses  
  Create a new expense

- PUT /api/expenses/:id  
  Update an existing expense

- DELETE /api/expenses/:id  
  Delete an expense

---

## Project Structure

```
expense-tracker/
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── ExpenseList.jsx
│   │   │   └── ExpenseForm.jsx
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── App.jsx
│   │   └── App.css
│
├── backend/
│   ├── config/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── server.js
```

---

## Screenshots

- Home Page (Expense List)

<img width="1899" height="908" alt="Screenshot 2026-04-08 224730" src="https://github.com/user-attachments/assets/792da7aa-25d9-4d95-8a56-f7510e85ad56" />



- Add Expense Page

<img width="1898" height="903" alt="Screenshot 2026-04-08 224757" src="https://github.com/user-attachments/assets/fb1eaffb-e8a2-43b7-85f1-9452e24f640b" />



- Edit Expense Page

<img width="1898" height="908" alt="Screenshot 2026-04-08 224822" src="https://github.com/user-attachments/assets/4cb0745c-8d54-448d-9e17-bccf19710af8" />


---



### Backend setup

```
cd backend
npm install
npm start
```

### Frontend setup

```
cd frontend
npm install
npm run dev
```

---

## Conclusion

This project demonstrates a complete full-stack implementation using modern web technologies. It covers key concepts such as REST API development, frontend-backend integration, cloud deployment, and responsive UI design.

The application can be further enhanced by adding features such as user authentication, data visualization, and advanced filtering.
