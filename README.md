# Campus Connect – Frontend

A React-based frontend for **Campus Connect**, a campus event management platform with event discovery, registrations, authentication, and ML-powered placement prediction.

## Tech Stack

- **React 19** – UI development
- **Vite 8** – Development server and build tooling
- **React Router 7** – Client-side routing
- **Nginx** – Production web server
- **Docker** – Containerization

## Features

- Browse and explore campus events
- View event details
- User registration and login
- Protected routes
- Create and manage events
- Placement prediction through the ML service
- Responsive user interface

## Project Structure

```text
campus-connect-frontend/
├── public/
├── src/
│   ├── components/
│   ├── data/
│   ├── pages/
│   ├── App.jsx
│   ├── AuthContext.jsx
│   ├── api.js
│   ├── App.css
│   └── index.css
├── .env.example
├── Dockerfile
├── nginx.conf
├── package.json
└── vite.config.js
```

## Prerequisites

- Node.js 24 (recommended)
- npm
- Git

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/arsh-grover/campus-connect-frontend.git
cd campus-connect-frontend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create your local environment file:

```bash
cp .env.example .env
```

Configure the following variables:

| Variable | Description | Default |
|---|---|---|
| `VITE_API_URL` | Backend API URL | `http://localhost:3001` |
| `VITE_ML_URL` | ML service URL | `http://localhost:8000` |

Example:

```env
VITE_API_URL=http://localhost:3001
VITE_ML_URL=http://localhost:8000
```

Make sure the backend and ML services are running at these URLs.

### 4. Start the development server

```bash
npm run dev
```

Vite will display the local development URL, usually:

```text
http://localhost:5173
```

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Build the production application |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run Oxlint |
| `npm run api` | Start JSON Server using `db.json` on port 3001 |

**Note:** The JSON Server script is optional and intended for local mock-data use. Do not run it on port 3001 simultaneously with the actual backend.

## Docker Deployment

The frontend includes a multi-stage Dockerfile.

- Stage 1: Installs dependencies and builds the React application.
- Stage 2: Uses Nginx to serve the generated production files.

### Build the Docker image

```bash
docker build \
  --build-arg VITE_API_URL=http://localhost:3001 \
  --build-arg VITE_ML_URL=http://localhost:8000 \
  -t campus-connect-frontend .
```

### Run the container

```bash
docker run -d \
  -p 8080:80 \
  --name campus-frontend \
  campus-connect-frontend
```

Open:

```text
http://localhost:8080
```

**Important:** Vite environment variables are embedded during the build process. For deployment, replace the local URLs with the publicly reachable backend and ML service URLs before building the image.

## Related Repositories

Campus Connect is organized into three independent repositories:

- [Frontend](https://github.com/arsh-grover/campus-connect-frontend)
- [Backend](https://github.com/arsh-grover/campus-connect-backend)
- [ML Service](https://github.com/arsh-grover/campus-connect-ml-service)

## License

This project currently uses the ISC license declared in `package.json`.
