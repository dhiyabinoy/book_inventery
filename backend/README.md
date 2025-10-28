# Backend (Node.js + Express + MongoDB)

## Setup
1. Copy `.env.example` to `.env` and set `MONGO_URI` and `PORT` if needed.
2. Install dependencies:
   ```bash
   cd backend
   npm install
   ```
3. Start server:
   ```bash
   npm run dev    # development with nodemon
   npm start      # production
   ```
The API will be available at `http://localhost:5000/api/books`
