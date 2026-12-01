# System Architecture

## 1. Architecture Overview

CareerConnect follows a client-server architecture that separates the user interface, backend processing, and data storage.

The system consists of three main components:

- **Frontend:** Provides the user interface and allows candidates and recruiters to interact with the platform.
- **Backend:** Handles application logic, authentication, API requests, and communication with the database.
- **Database and Storage:** Stores application data and uploaded files.

## 2. Technology Stack

| Component | Technology | Purpose |
|---|---|---|
| Frontend | React, JavaScript, HTML, CSS | User interface and interactions |
| Backend | Python, FastAPI | API development and application logic |
| ORM | SQLAlchemy | Database operations |
| Data Validation | Pydantic | Request and data validation |
| Database | PostgreSQL | Persistent application data |
| Database Platform | Supabase | Database hosting and services |
| File Storage | Supabase Storage | Resume and file storage |
| Version Control | Git and GitHub | Source code management |

## 3. System Components

### Frontend

The frontend is developed using React and provides separate interfaces for job seekers and recruiters.

It is responsible for:

- Displaying application pages and dashboards.
- Collecting user input through forms.
- Displaying job postings and application information.
- Communicating with backend API endpoints.
- Presenting information retrieved from the backend.

### Backend

The backend is developed using Python and FastAPI.

It is responsible for:

- Processing frontend API requests.
- Handling user registration and authentication.
- Enforcing role-based access and permissions.
- Managing user profiles and resumes.
- Processing job postings and applications.
- Retrieving and updating application information.
- Communicating with the database and storage services.

SQLAlchemy is used for database interactions, while Pydantic supports data validation.

### Database and Storage

CareerConnect uses PostgreSQL through Supabase to store structured application data.

Supabase Storage is used to manage uploaded files, including resumes.

The database supports the relationships between users, job postings, and applications.

## 4. Architecture Flow

The general communication flow is:

1. A user interacts with the React frontend.
2. The frontend sends an API request to the FastAPI backend.
3. The backend validates the request and processes the required operation.
4. The backend communicates with PostgreSQL or Supabase Storage when necessary.
5. The backend returns a response to the frontend.
6. The frontend displays the updated information to the user.

## 5. High-Level Architecture Diagram

```text
       JOB SEEKER / RECRUITER
                  |
                  v
          REACT FRONTEND
                  |
             API Requests
                  |
                  v
          FASTAPI BACKEND
                  |
          +-------+-------+
          |               |
          v               v
     SQLALCHEMY       APPLICATION
          |             LOGIC
          v
      POSTGRESQL
       (SUPABASE)
          |
          v
    SUPABASE STORAGE
    (Uploaded Files)