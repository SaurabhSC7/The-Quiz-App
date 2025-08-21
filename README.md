# The-Quiz-App
Django-React based Quiz application

---

**Description**

The Quiz App is a full-stack web application built with Django for the backend API and React (using Vite) for the frontend UI. It offers users a simple quiz interface to test their full stack development knowledge with multiple-choice questions, tracks scores, and saves results to the backend.

---

**Project Structure**
```
The-quiz-app/
├── backend/     # Django REST API for quiz data and user submissions
├── frontend/    # React frontend application (Vite-based)
```

---

**Prerequisites**

- Python 3.8+ and pip
- Node.js 14+ and npm or yarn

---

**Backend Setup (Django)**

1. Navigate to the backend directory:
    ```bash
    cd ./backend
    ```

2. (Recommended) Create and activate a virtual environment:
    ```bash
    python -m venv venv
    # On macOS/Linux
    source venv/bin/activate
    # On Windows
    venv\Scripts\activate
    ```

3. Install backend dependencies:
    ```bash
    pip install -r requirements.txt
    ```

4. Apply database migrations:
    ```bash
    python manage.py migrate
    ```

5. (Optional) Create superuser for admin access:
    ```bash
    python manage.py createsuperuser
    ```

6. Run the backend development server:
    ```bash
    python manage.py runserver
    ```

7. The API will be available at: `http://127.0.0.1:8000/`

---

**Frontend Setup (React with Vite)**

1. Navigate to the frontend directory:
    ```bash
    cd ./frontend
    ```

2. Install frontend dependencies:
    ```bash
    npm install
    ```

3. Start the React development server:
    ```bash
    npm run dev
    ```

4. The frontend app will be available at (default Vite port): `http://localhost:5173/`

---

__FYI, This application is prepared only for learning purpose and displays a basic
full stack project developed using django as backend and react as frontend.__
