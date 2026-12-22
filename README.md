# Inventra | Product Management System

Inventra is a full-stack web application for managing a product catalog. It combines a React frontend with a Node.js and Express REST API and MongoDB for persistent product storage.

The application provides a responsive interface for viewing, creating, editing and deleting products without manually changing database records.

## Features

- View products stored in a MongoDB database.
- Add new products through a product creation interface.
- Update existing product information.
- Delete products from the catalog.
- Switch between light and dark themes.
- Manage client-side state with Zustand.
- Persist product changes through the Express REST API.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, Vite, Chakra UI, React Router |
| State management | Zustand |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| API | REST, JSON |
| Code quality | ESLint, Prettier |

## Application Architecture

```text
React frontend
      |
      | REST API / JSON
      v
Express routes and controllers
      |
      v
Mongoose models
      |
      v
MongoDB
```

The frontend displays the catalog and sends product operations to the backend. Express routes requests to the relevant controllers, which use Mongoose to interact with MongoDB.

## Project Structure

```text
inventra-mern/
├── backend/
│   ├── config/        # Database connection
│   ├── controllers/   # Product request handlers
│   ├── models/        # Database models
│   ├── routes/        # API routes
│   └── server.js      # Express entry point
├── frontend/          # React application and Vite configuration
├── package.json       # Dependencies and scripts
└── README.md
```

## Getting Started

### Prerequisites

- Git
- Node.js 20 or later and npm
- A local MongoDB instance or a MongoDB Atlas database

### 1. Clone the repository

```bash
git clone https://github.com/arisha-30/inventra-mern.git
cd inventra-mern
npm install
```

### 2. Configure the environment

Create a `.env` file in the project root:

```env
MONGO_URI=mongodb://127.0.0.1:27017/inventra
PORT=5000
```

For MongoDB Atlas, replace the example URI with your own database connection string. Do not commit credentials or the `.env` file to GitHub.

### 3. Run the backend

From the project root:

```bash
npm run backend
```

With the example configuration, the backend runs on `http://localhost:5000`.

### 4. Run the frontend

Open a second terminal in the project root:

```bash
npm run frontend
```

Open the local URL shown in the Vite terminal output.

## REST API

The product route is mounted at `/api/products`. The application uses it for catalog retrieval, product creation, product updates and deletion.

## Production Build

Run the following commands from the project root in a shell that supports the project's environment-variable syntax:

```bash
npm run build
npm start
```

The Express production server serves the compiled frontend from `frontend/dist`.

On Windows PowerShell, if the provided backend or start script fails because of the inline environment-variable syntax, use:

```powershell
$env:NODE_ENV = "development"
node --watch ./backend/server.js
```

For a production build on Windows:

```powershell
npm run build
$env:NODE_ENV = "production"
node ./backend/server.js
```

## Code Quality

```bash
npm run lint
npm run prettier
```

## Credits

This repository is based on a MERN product-store tutorial and the original implementation credited to [Pedro Trasfereti](https://github.com/pedrotrasfereti). The learning resource is available on [YouTube](https://www.youtube.com/watch?v=O3BUHwfHf84).

Current repository: [arisha-30/inventra-mern](https://github.com/arisha-30/inventra-mern).
