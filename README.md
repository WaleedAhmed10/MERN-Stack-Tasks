# MERN Stack Tasks

A collection of Web Engineering laboratory exercises and mini-projects exploring frontend development with React and backend development with Node.js, Express, and MongoDB.

## Projects and Exercises

- **React Mini Project:** Small React components and exercises covering counters, click tracking, parent-child components, and passing data between components.
- **Lab 9 – Authentication Backend:** An Express and MongoDB backend with user model and authentication routes. The backend dependencies include password hashing and JSON Web Token support.
- **Lab 10 – Product Application:** A React/Vite frontend with product form and product list components, connected to an Express/Mongoose backend with product routes and model.
- **Student Feedback System:** A full-stack application with a React frontend and an Express/Mongoose backend for submitting and viewing student feedback.
- **Lab Documents:** PDF instructions and supporting Web Engineering lab material are included.

## Technology Stack

- **Frontend:** React, JavaScript, Vite, Axios (where used)
- **Backend:** Node.js, Express.js
- **Database:** MongoDB with Mongoose
- **Development tools:** npm and Nodemon

## Running a Project

Each full-stack exercise is kept in its own folder. Open a terminal in the relevant backend or frontend directory and install its dependencies:

```bash
npm install
```

Start the backend using the script provided in its `package.json` (commonly `npm run dev` or `npm start`). In a separate terminal, install the frontend dependencies and run:

```bash
npm run dev
```

Check the individual project's source and configuration for its required environment variables, MongoDB connection settings, and API port. Configure these locally before starting the application.

## Note

The repository contains multiple independent exercises rather than one single combined application. Run each project from its own frontend/backend directories.
