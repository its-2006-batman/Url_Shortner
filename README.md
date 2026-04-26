# URL Shortener Project

Full-stack URL shortener built with:
- Frontend: React + Vite + Tailwind + MUI
- Backend: Spring Boot + Spring Security (JWT) + Spring Data JPA
- Database: PostgreSQL

## Project Structure

```text
url-shortener-project/
  url-shortener-react/   # React frontend
  url-shortener-sb/      # Spring Boot backend
```

## Features

- User registration and login
- JWT-based authentication and protected endpoints
- Create short URLs
- Redirect short URL to original URL
- Dashboard for user-created URLs
- Click analytics by date ranges

## Tech Stack

### Frontend (`url-shortener-react`)
- React 18
- Vite 6
- TailwindCSS
- MUI
- Axios
- React Query
- React Router
- Chart.js

### Backend (`url-shortener-sb`)
- Java 23
- Spring Boot 3.4
- Spring Security
- Spring Data JPA
- PostgreSQL
- JJWT
- Maven Wrapper

## Prerequisites

- Node.js 18+ and npm
- Java 23
- PostgreSQL

## Environment Variables

### Backend (`url-shortener-sb`)

Set these environment variables before running Spring Boot:

- `DATABASE_URL`
- `DATABASE_USERNAME`
- `DATABASE_PASSWORD`
- `DATABASE_DIALECT` (example: `org.hibernate.dialect.PostgreSQLDialect`)
- `JWT_SECRET` (Base64-encoded secret key)
- `FRONTEND_URL` (example: `http://localhost:5173`)

Example (PowerShell):

```powershell
$env:DATABASE_URL="jdbc:postgresql://localhost:5432/url_shortener"
$env:DATABASE_USERNAME="postgres"
$env:DATABASE_PASSWORD="your_password"
$env:DATABASE_DIALECT="org.hibernate.dialect.PostgreSQLDialect"
$env:JWT_SECRET="your_base64_secret"
$env:FRONTEND_URL="http://localhost:5173"
```

### Frontend (`url-shortener-react`)

Create `.env` in `url-shortener-react`:

```env
VITE_BACKEND_URL=http://localhost:8080
```

## Run Locally

### 1) Run Backend

```powershell
cd url-shortener-sb
.\mvnw.cmd spring-boot:run
```

Backend runs on `http://localhost:8080`.

### 2) Run Frontend

```powershell
cd url-shortener-react
npm install
npm run dev
```

Frontend runs on `http://localhost:5173` (default Vite port).

## Core API Endpoints

### Auth
- `POST /api/auth/public/register`
- `POST /api/auth/public/login`

### URL Mapping (requires `Authorization: Bearer <token>`)
- `POST /api/urls/shorten`
- `GET /api/urls/myurls`
- `GET /api/urls/analytics/{shortUrl}?startDate=...&endDate=...`
- `GET /api/urls/totalClicks?startDate=...&endDate=...`

### Redirect
- `GET /{shortUrl}` -> `302` redirect to original URL

## Build Commands

### Frontend

```powershell
cd url-shortener-react
npm run build
npm run preview
```

### Backend

```powershell
cd url-shortener-sb
.\mvnw.cmd clean package
```

## Docker (Backend)

Backend includes a Dockerfile in `url-shortener-sb`.

```powershell
cd url-shortener-sb
docker build -t url-shortener-sb .
docker run -p 8080:8080 --env-file .env url-shortener-sb
```

## Notes

- CORS allows requests only from `FRONTEND_URL`.
- JWT expiration is configured in backend properties (`jwt.expiration`).
- The backend currently uses `spring.jpa.hibernate.ddl-auto=update`.
