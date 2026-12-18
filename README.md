# Project Assignment Tracking System (FSD-33) — Frontend

A responsive React-based web application that provides separate workspaces for **MANAGER** and **DEVELOPER** users. It connects to the Project Assignment Tracking System REST API to manage projects, allocate developers, and view project assignments and timelines.

## Live Application

- **Frontend:** https://project-assignment-tracking-system.vercel.app/
- **Backend API:** https://project-assignment-tracking-system-app.onrender.com
- **Swagger API Documentation:** https://project-assignment-tracking-system-app.onrender.com/swagger-ui/index.html

## Project Overview

The frontend provides a user-friendly interface for the FSD-33 Project Assignment Tracking System. Users register or sign in, and the application displays features according to their assigned role. The frontend sends requests to the Spring Boot backend and uses JWT authentication for protected operations.

## Main Features

### 1. User Registration and Login
- Registration form collects full name, email, password, and account role.
- Supports MANAGER and DEVELOPER roles.
- Login uses email and password.
- The returned JWT token and session details are stored in browser local storage for the signed-in session.
- Users can sign out from the workspace.

### 2. Manager Workspace
- Dashboard overview showing project, developer, assignment, active assignment, and completed assignment information.
- View all projects.
- Create projects with name, description, start date, and end date.
- View registered developers.
- Assign a developer to a selected project.
- View project assignment records and refresh workspace data.

### 3. Developer Workspace
- Dashboard showing the developer's assigned projects and assignment information.
- View projects assigned to the signed-in developer.
- View project details and start/end dates.
- View a timeline of assigned projects.
- Refresh workspace data.

### 4. Role-Based User Interface
- Manager-specific navigation includes Overview, Projects, Team, and Assignments.
- Developer-specific navigation includes Overview, Projects, and My Timeline.
- The frontend presents the relevant screens based on the authenticated user's role. Backend authorization remains responsible for securing protected API operations.

### 5. API Integration and Error Handling
- Communicates with the Spring Boot backend using HTTP requests.
- Sends the JWT as a Bearer token for protected API calls.
- Displays API and network error messages in the interface.
- Refreshes project, developer, and assignment data after manager actions.

## REST API Endpoints Used by the Frontend

The frontend consumes the following backend endpoints.

Base URL: `https://project-assignment-tracking-system-app.onrender.com`

| Method | Endpoint | User / Access | Frontend Usage |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Creates a MANAGER or DEVELOPER account from the registration form. |
| POST | `/api/auth/login` | Public | Signs in the user and receives the authentication token and user details. |
| GET | `/api/manager/projects` | MANAGER | Loads projects for the manager dashboard and project selection. |
| POST | `/api/manager/projects` | MANAGER | Submits the create-project form. |
| GET | `/api/manager/developers` | MANAGER | Loads registered developers for the team page and assignment form. |
| GET | `/api/manager/assignments` | MANAGER | Loads assignment records for the dashboard and assignments page. |
| POST | `/api/manager/assignments` | MANAGER | Submits a project and developer selection to create an assignment. |
| GET | `/api/developer/assignments` | DEVELOPER | Loads the signed-in developer's assignments, project details, and timeline. |

### Authentication for Protected API Requests

For protected endpoints, the frontend adds the token returned by the login endpoint to the request header:

```http
Authorization: Bearer <JWT_TOKEN>
Content-Type: application/json
```

The frontend does not include the token in public registration or login requests.

## Technology Stack

- **Frontend Library:** React
- **Build Tool and Development Server:** Vite
- **Programming Language:** JavaScript
- **Styling:** CSS
- **Icons:** Lucide React
- **Backend Integration:** REST API using Fetch
- **Authentication:** JWT Bearer token
- **Frontend Hosting:** Vercel

## Environment Configuration

The backend URL is configured using the Vite environment variable:

```env
VITE_API_URL=https://project-assignment-tracking-system-app.onrender.com
```

If this variable is not supplied, the frontend API helper uses the same deployed Render backend URL as its default.

For local development, create a `.env` file in the frontend project root when you need to override the API URL. Do not commit private credentials or secrets to the repository.

## Run the Frontend Locally

1. Install Node.js and npm.
2. Clone this repository and open the frontend project folder in a terminal.
3. Install dependencies:

```bash
npm install
```

4. Start the Vite development server:

```bash
npm run dev
```

5. Open the local URL printed by Vite, usually `http://localhost:5173`.

Make sure the backend is running and its CORS configuration allows the local frontend origin.

## Deployment

- The frontend is deployed on **Vercel**.
- The backend REST API is deployed separately on **Render**.
- The frontend communicates with the deployed backend using `VITE_API_URL`.
- The backend must allow the deployed frontend origin through its CORS configuration.

## Related Backend Repository

The backend repository contains the Spring Boot REST API, business logic, MongoDB persistence, JWT authentication, and role-based API authorization:

https://github.com/vrohith070707-cloud/Project-Assignment-Tracking-System-app

Refer to the backend Swagger UI for interactive API documentation:

https://project-assignment-tracking-system-app.onrender.com/swagger-ui/index.html
