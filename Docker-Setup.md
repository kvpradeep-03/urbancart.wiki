# UrbanCart Docker Architecture & Build Lifecycle

UrbanCart uses a **multi-stage Docker build** to produce a lightweight, secure, and production-ready container.

This build separates development tooling from runtime execution, ensuring the final image is optimized for performance, security, and cloud deployment.

---

## Why Multi-Stage Builds? ##

Traditional Docker builds include everything needed to build and run an app.  
Multi-stage builds separate responsibilities:

| Stage | Purpose | Ships to Production |
|------|--------|-------------------|
| Frontend Builder | Build React assets |  No |
| Python Builder | Compile dependencies |  No |
| Runtime Image | Run the application | Yes |

This reduces image size and attack surface.

---

# End-to-End Build Lifecycle #

## Stage 1:  Frontend Builder (React Build) ##
### Base Image ###
```
FROM node:18 AS frontend-builder
```
Uses `Node.js` to build the React application.

### Working Directory
```
WORKDIR /app/frontend
```
All frontend operations occur inside this directory.

### Build-Time Environment Variable
```
ARG VITE_API_URL
ENV VITE_API_URL=$VITE_API_URL
```
 - `ARG` receives value during docker build.
 - `ENV` makes it available during build.

This injects the backend API URL into the React build.

#### Example:
```
docker build --build-arg VITE_API_URL=https://urbancart-w92a.onrender.com/api .
Install Frontend Dependencies
COPY frontend/package*.json ./
RUN npm install
```
Only package files are copied first to leverage Docker layer caching.
Dependencies are needed only for building — not runtime.
```
Build React App
COPY frontend/ ./
RUN npm run build
```

Produces optimized static files:
```
/app/frontend/dist
```
These include HTML, CSS, JS, and images.

## Stage 2: Python Dependency Builder
### Base Image
```
FROM python:3.11-slim AS python-builder
```
`Slim image` used for efficient builds.

### Python Runtime Optimizations
```
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
```
 - prevents `.pyc` file creation
 - ensures real-time logging output

### Install Build Dependencies
```
RUN apt-get update && apt-get install -y \
    gcc \
    default-libmysqlclient-dev \
    pkg-config \
    && rm -rf /var/lib/apt/lists/*
```
 - These tools are required to compile Python packages such as `mysqlclient`

 - They are removed later to keep the final image lightweight.

### Install Python Dependencies
```
COPY requirements.txt .
RUN pip install --prefix=/install --no-cache-dir -r requirements.txt
```
 - Dependencies are installed into:
    ```
    /install
    ```

 - This allows copying only compiled dependencies to the final image.

## Stage 3: Runtime Container (Production Image)
### Base Image
```
FROM python:3.11-slim AS runtime
```
This is the final container that runs in production.

### Python Runtime Settings
```
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
```
Ensures efficient execution and logging.

### Install Runtime Dependencies Only
```
RUN apt-get update && apt-get install -y \
    libmariadb3 \
    && rm -rf /var/lib/apt/lists/*
```
Required for `MySQL compatibility` with `mysqlclient`.

#### Note:
`MariaDB client` is used due to compatibility with `Debian-based slim images`.

### Copy Installed Python Packages
```
COPY --from=python-builder /install /usr/local
```
This copies compiled dependencies without including build tools.

### Copy Application Source Code
```
COPY . .
```
Copies project files (excluding .dockerignore).

### Copy Built Frontend Assets
```
COPY --from=frontend-builder /app/frontend/dist /app/frontend/dist
```
Transfers compiled frontend into the Django project.

### Collect Static Files
```
RUN python manage.py collectstatic --noinput
```
Django gathers all static files into:
```
/staticfiles
```
This prepares assets for production serving.

## Port Configuration
```
EXPOSE 10000
```

`Render` uses `port 10000` by default in Docker mode.

## Application Startup
```
CMD ["sh", "-c", "gunicorn urbancart.wsgi:application --bind 0.0.0.0:$PORT"]
```
 - uses `Gunicorn` for production `WSGI serving`
 - binds to dynamic `$PORT`
 - `sh -c` enables environment variable substitution

## CMD To Build the Docker Image
```
docker build \
  --build-arg VITE_API_URL=http://localhost:8000/api \
  -t urbancart:dev .
```
## CMD To Run Container Locally
```
docker run -p 8000:8000 \
  -e PORT=8000 \
  --env-file .env \
  urbancart:dev
```

App will be available at
```
http://localhost:8000
```

--- 

## Runtime Behavior in `Render`

 - When the container is deployed on Render, `$PORT` is assigned automatically
 - environment variables are injected securely
container starts via `Gunicorn`
 - `static files` are served from collected assets

---

## Docker Layer Optimization Strategy

This Dockerfile optimizes performance by:

✔ separating build & runtime stages <br>
✔ leveraging layer caching <br>
✔ installing dependencies in isolated stages <br>
✔ removing build tools from final image <br>
✔ copying only necessary artifacts <br>