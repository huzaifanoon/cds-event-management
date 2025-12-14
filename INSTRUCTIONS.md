# Project Setup and Running Instructions

This guide provides step-by-step instructions to set up and run the **CDS Event Management System**.

## Prerequisites

Ensure you have the following installed on your system:
- **Node.js**: (Version 18+ recommended) [Download Node.js](https://nodejs.org/)
- **Python**: (Version 3.8+ recommended) [Download Python](https://www.python.org/)
- **PostgreSQL**: [Download PostgreSQL](https://www.postgresql.org/)

---

## 1. Backend Setup

The backend is built with FastAPI and uses PostgreSQL for the database.

### Step 1: Navigate to the Backend Directory
Open your terminal and navigate to the `backend` folder:
```bash
cd backend
```

### Step 2: Create a Virtual Environment
Create a Python virtual environment to manage dependencies:
```bash
python -m venv venv
```

### Step 3: Activate the Virtual Environment
- **Windows (PowerShell):**
  ```powershell
  .\venv\Scripts\activate
  ```
- **Windows (Command Prompt):**
  ```cmd
  venv\Scripts\activate
  ```
- **Mac/Linux:**
  ```bash
  source venv/bin/activate
  ```

### Step 4: Install Dependencies
Install the required Python packages:
```bash
pip install -r requirements.txt
```

### Step 5: Configure Environment Variables
Create a `.env` file in the `backend` directory (if it doesn't exist) and add your database and security configurations.
Example content:
```ini
DATABASE_URL=postgresql+asyncpg://postgres:Admin@localhost:5432/cds_db
SECRET_KEY=your_secret_key_here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```
> **Note:** Update `postgres:Admin` with your actual PostgreSQL username and password.

### Step 6: Create the Database
This script will create the `cds_db` database if it doesn't exist:
```bash
python create_db.py
```

### Step 7: Run the Backend Server
Start the FastAPI server:
```bash
uvicorn main:app --reload
```
The backend will run at `http://localhost:8000`. You can view the API documentation at `http://localhost:8000/docs`.

---

## 2. Frontend Setup

The frontend is built with React and Vite.

### Step 1: Navigate to the Frontend Directory
Open a new terminal window (keep the backend running) and navigate to the `frontend` folder:
```bash
cd frontend
```

### Step 2: Install Dependencies
Install the Node.js dependencies:
```bash
npm install
```

### Step 3: Run the Development Server
Start the frontend application:
```bash
npm run dev
```

The application should now be accessible at `http://localhost:5173`.

---

## Summary of Running Commands

**Terminal 1 (Backend):**
```bash
cd backend
.\venv\Scripts\activate
uvicorn main:app --reload
```

**Terminal 2 (Frontend):**
```bash
cd frontend
npm run dev
```
