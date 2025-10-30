# fullstack-docker-app

This repository is a scaffold for the Kalvium mini project: Full-stack app with React frontend, Express backend, and PostgreSQL database.

Project structure:

fullstack-docker-app/
├── backend/
│   ├── app.js
│   └── package.json
├── frontend/
│   ├── package.json
│   └── src/
│       └── App.js
├── db-data/  # For database volume
├── docker-compose.yml  # Placeholder for docker-compose
├── .env  # Environment variables for services
└── README.md

How to run (development):

- Start the backend: cd backend && npm install && npm start
- Start the frontend: cd frontend && npm install && npm start

Notes:
- Dockerfiles and docker-compose.yml are placeholders for future steps in the assignment.
- Ensure PostgreSQL is running and environment variables in `.env` are set if you want to connect the backend to a DB.
