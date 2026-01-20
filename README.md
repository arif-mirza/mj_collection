# E-Commerce Store - Full Stack Application

A full-stack e-commerce application built with React (frontend) and Node.js/Express (backend).

## Features

- Product CRUD operations (Create, Read, Update, Delete)
- User Authentication (Register/Login)
- Product filtering by category
- Responsive design with Bootstrap
- Image upload support

## Tech Stack

### Frontend
- React 18
- React Router DOM
- Bootstrap 5
- React Toastify
- Vite

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT Authentication
- bcryptjs for password hashing

## Setup Instructions

### Backend Setup

1. Navigate to the server directory:
```bash
cd server
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the server directory:
```env
MONGO_URI=mongodb://localhost:27017/ecommerce
PORT=8000
JWT_SECRET=your-secret-key-change-this-in-production
```

4. Start the server:
```bash
node server.js
```

The server will run on `http://localhost:8000`

### Frontend Setup

1. Navigate to the client directory:
```bash
cd client
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the client directory (optional):
```env
VITE_API_URL=http://localhost:8000/api
```

4. Start the development server:
```bash
npm run dev
```

The frontend will run on `http://localhost:5173` (or another port if 5173 is taken)

## API Endpoints

### Products
- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get single product
- `POST /api/products` - Create new product
- `PUT /api/products/:id` - Update product
- `DELETE /api/products/:id` - Delete product

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user

## Project Structure

```
e_commence_store/
├── client/                 # Frontend React application
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── pages/          # Page components
│   │   ├── utils/          # Utility functions (API calls)
│   │   └── Auth/           # Authentication components
│   └── package.json
│
└── server/                 # Backend Node.js application
    ├── config/             # Database configuration
    ├── controllers/        # Route controllers
    ├── models/             # Mongoose models
    ├── routes/             # Express routes
    └── server.js           # Entry point
```

## Notes

- Redux has been removed from the frontend. All state management is now done with React hooks and API calls.
- The backend uses MongoDB. Make sure MongoDB is running on your system.
- JWT tokens are stored in localStorage after successful login/registration.




