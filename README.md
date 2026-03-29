# Backend Developer Intern Task

A full-stack application featuring a secure Node.js/Express backend with JWT authentication and Role-Based Access Control, paired with a React frontend built with Vite.

## Setup Instructions

### Prerequisites
- Node.js (v16+ recommended)
- npm

### 1. Backend Setup
1. Navigate to the `backend` directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the `backend` directory (one is already provided) with the following content:
   ```env
   PORT=5000
   JWT_SECRET=super_secret_jwt_key_for_testing
   NODE_ENV=development
   ```
4. Start the backend server:
   ```bash
   npm run dev
   ```
   *The backend runs on `http://localhost:5000` by default. SQLite database will be initialized automatically.*

### 2. Frontend Setup
1. Open a new terminal and navigate to the `frontend` directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the frontend development server:
   ```bash
   npm run dev
   ```
   *The frontend runs on `http://localhost:5173` (or the port Vite outputs in the terminal).*

## Tech Stack
**Backend**:
- Node.js & Express.js
- SQLite (via Sequelize ORM)
- JSON Web Token (JWT) for Authentication
- bcrypt for Password Hashing
- Joi for Validation
- Swagger for API Documentation

**Frontend**:
- React.js (Vite)
- React Router DOM
- Axios
- Lucide React (Icons)
- Vanilla CSS with Glassmorphism UI

## API Endpoints

### Auth `POST /api/v1/auth/register`
- Registers a new user.
- **Body**: `{ username, email, password, role (optional: 'user' | 'admin') }`

### Auth `POST /api/v1/auth/login`
- Authenticates a user and returns a JWT token.
- **Body**: `{ email, password }`

### Tasks `GET /api/v1/tasks` (Protected)
- Retrieves tasks. Regular users see their own tasks. Admins see all tasks.

### Tasks `POST /api/v1/tasks` (Protected)
- Creates a new task.
- **Body**: `{ title, description, status (optional: 'pending', 'in-progress', 'completed') }`

### Tasks `GET /api/v1/tasks/:id` (Protected)
- Retrieves a specific task.

### Tasks `PUT /api/v1/tasks/:id` (Protected)
- Updates a specific task.
- **Body**: `{ title, description, status }`

### Tasks `DELETE /api/v1/tasks/:id` (Protected)
- Deletes a specific task.

*Interactive API Documentation is available via Swagger at `http://localhost:5000/api-docs` when the backend is running.*

## Authentication Flow
1. User creates an account via the Register page. Password is hashed using `bcrypt` before storing in the database.
2. User logs in with email and password. The server compares the provided password with the hashed password using bcrypt.
3. Upon success, the server generates a JSON Web Token (JWT) signed with a secret key, wrapping the user ID payload.
4. The client (React app) stores the token in `localStorage` and includes it in the `Authorization: Bearer <token>` header for all subsequent API requests.
5. Protected routes (like `/tasks`) are intercepted by the `authMiddleware`, verifying the JWT signature.

## Database Schema
The database uses SQLite, meaning no complex setup is required. The models are defined using Sequelize ORM, which makes the schema highly portable.

**User Model**:
- `id`: UUID (Primary Key)
- `username`: String (Unique)
- `email`: String (Unique, Email Validation)
- `password`: String (Hashed)
- `role`: Enum ('user', 'admin')

**Task Model**:
- `id`: UUID (Primary Key)
- `title`: String
- `description`: Text
- `status`: Enum ('pending', 'in-progress', 'completed')
- `userId`: UUID (Foreign Key linking to User)

## Scalability Notes
Currently, the application is designed to be highly accessible and runs locally using an SQLite embedded database. However, the architectural foundation has been built with scaling in mind:

- **Database Portability**: The usage of Sequelize ORM means migrating to PostgreSQL, MySQL, or MariaDB is as simple as changing the `dialect` configuration and connection string. For horizontal scaling, a distributed relational database like PostgreSQL should be utilized.
- **Stateless Authentication**: Because we are utilizing JWTs, the server stores no session states. This allows for horizontal scaling behind a Load Balancer where any Node.js instance can fulfill incoming requests without "sticky sessions".
- **Caching**: The backend could be extended to use Redis for caching frequent database queries (e.g., pulling a large number of tasks) or mitigating brute force attacks with rate limits.
- **Microservices vs Monolith**: The `controllers`, `routes`, and `models` abstractions keep the app modular. Should the application grow, different domain logic (like user management vs task tracking) could easily be decoupled into Microservices communicating over events or internal REST/gRPC calls. 
- **Dockerization**: For deployment readiness, both frontend and backend directories can be wrapped in `Dockerfiles` and orchestrated using `docker-compose` or Kubernetes, ensuring a predictable runtime environment across development, staging, and production.
