# CDS Event Management System

## About the Project
CDS Event Management System is a full stack comprehensive platform designed to streamline the organization, management, and tracking of events, artists, and bookings. The application is built using a modern Single Page Application (SPA) architecture, providing a seamless and dynamic user experience powered by a robust and efficient RESTful API backend.

## Architecture
**Single Page Application (SPA) with RESTful API**: The frontend delivers a fast, interactive user interface by communicating asynchronously with the backend RESTful API, which efficiently handles data management, business logic, and security.

## Technologies Used
- **Frontend**: React (built with Vite), React Router DOM for navigation, TailwindCSS for styling, Axios for API data fetching.
- **Backend**: FastAPI (Python), Uvicorn (ASGI server), Pydantic for data validation, Passlib and JWT for secure authentication.
- **Database**: PostgreSQL (relational database), managed with SQLAlchemy ORM and asyncpg for asynchronous operations.

## Key Features
- **User Authentication & Authorization**: Secure login and registration with JWT-based role management ensuring strict access control.
- **Event Management**: Full CRUD (Create, Read, Update, Delete) module for organizing, tracking, and publishing events seamlessly.
- **Artist Management**: Dedicated directory and dashboard for listing artist profiles, verifying credentials, and assigning to events.
- **Booking System**: Streamlined tools to process and manage event bookings for artists or participants with minimal friction.
- **Responsive UI/UX**: Clean, responsive layout designed with modern TailwindCSS methodologies, ensuring cross-device compatibility.
- **Secure Data Handling**: Integrated CORS controls and encrypted password storage.

## Screenshot
<img src="1.png"> 
<img src="2.png">
<img src="3.png">
<img src="4.png">
<img src="5.png">
<img src="6.png">

## How to Run locally

### Prerequisites
- **Node.js** (Version 18+)
- **Python** (Version 3.8+)
- **PostgreSQL** running locally

### 1. Backend Setup & Configuration
1. Open a terminal and navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Create and activate a Python virtual environment:
   - **Windows:** `python -m venv venv` and `.\venv\Scripts\activate`
   - **Mac/Linux:** `python3 -m venv venv` and `source venv/bin/activate`
3. Install the necessary Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Set up your `.env` file in the `backend/` directory with your PostgreSQL credentials:
   ```ini
   DATABASE_URL=postgresql+asyncpg://postgres:Admin@localhost:5432/cds_db
   SECRET_KEY=your_secret_key_here
   ALGORITHM=HS256
   ACCESS_TOKEN_EXPIRE_MINUTES=30
   ```
   *(Change `postgres:Admin` to your local postgres username and password)*
5. Auto-create the backend database:
   ```bash
   python create_db.py
   ```
6. Start the FastAPI backend server:
   ```bash
   uvicorn main:app --reload
   ```
   The backend will be live at `http://localhost:8000` (API Docs at `http://localhost:8000/docs`).

### 2. Frontend Setup
1. In a new terminal window, navigate to the frontend folder:
   ```bash
   cd frontend
   ```
2. Install npm dependencies:
   ```bash
   npm install
   ```
3. Start the Vite development server:
   ```bash
   npm run dev
   ```
   The frontend UI will be running at `http://localhost:5173`. Open this URL in your browser to interact with the application.
