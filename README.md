# FSD-33 Project Assignment Tracking System — Frontend

React + Vite dashboard for the Spring Boot / MongoDB / JWT backend. Includes Manager and Developer role-based screens, login/register, project creation, team listing, assignment management, project cards and developer timeline.

## Deploy on Vercel
1. Import this GitHub repository into Vercel.
2. Framework preset: **Vite**.
3. Build command: `npm run build`
4. Output directory: `dist`
5. Add environment variable `VITE_API_URL` with your deployed Spring Boot Render URL (base URL only, no endpoint path).
6. Deploy. Vercel will redeploy automatically on future commits.

## Local run
```bash
npm install
cp .env.example .env
npm run dev
```
Windows PowerShell: `Copy-Item .env.example .env`

Set `VITE_API_URL` in `.env` to your backend base URL. The app currently defaults to the Render service URL configured in `src/api.js`.

## Backend API integration
- `POST /api/auth/register` and `POST /api/auth/login`
- Manager: `GET/POST /api/manager/projects`, `GET /api/manager/developers`, `GET/POST /api/manager/assignments`
- Developer: `GET /api/developer/assignments`
- JWT is stored in browser localStorage and sent as `Authorization: Bearer <token>` for protected calls.

## CORS
Configure the backend's `FRONTEND_ORIGIN` environment variable to the exact deployed Vercel origin, for example `https://your-app.vercel.app`. If you use a Vercel preview URL, allow that origin as well during testing.

## Notes
The UI uses the endpoint and DTO structure documented in the backend README. The backend is responsible for enforcing role access and preventing overlapping assignments.
