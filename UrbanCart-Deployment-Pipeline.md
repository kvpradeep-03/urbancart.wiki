# UrbanCart Deployment Pipeline

This `GitHub Actions` workflow automates the build and deployment process of the UrbanCart application.

Whenever new code is pushed to the main branch, the pipeline:
 - Fetches the latest source code
 - Builds a Docker image using a multi-stage build
 - Pushes the image to Docker Hub
 - Triggers deployment on Render

This ensures a fully automated `CI/CD` workflow.

### Required GitHub Secrets

The workflow requires the following secrets:
| Secret Name        | Purpose                                   |
|--------------------|-------------------------------------------|
| DOCKER_USERNAME    | Docker Hub username                      |
| DOCKER_PASSWORD    | Docker Hub password or access token      |
| VITE_API_URL       | Backend API URL used during build        |
| RENDER_DEPLOY_HOOK | Render deploy webhook URL                |


## Workflow Trigger
```
on:
  push:
    branches:
      - main
```
The workflow runs automatically whenever:
- Code is pushed to the main branch
- Changes are merged into main


The `main branch` represents the production-ready codebase.
This ensures deployments only occur from stable code.

## Job Definition
```
jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
```
Defines a job named build-and-deploy that runs on a GitHub-hosted `Ubuntu environment`.

Why **Ubuntu runner**?

GitHub provides a fresh Linux VM that includes:
 - Docker
 - Git
 - Build tools
 - Networking utilities

This ensures a consistent environment for every build.

## Step-by-Step Pipeline Execution
### 1. Checkout Repository Code
```
- name: Checkout main branch code
  uses: actions/checkout@v4
```
This Clones the repository and Downloads code into the runner environment

Why this is required?
 - The runner starts empty.
 - Without this step, there is no code to build.

### 2. Set Up Docker Buildx
```
- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v3
```
Docker Buildx is an advanced builder that enables:
 - Multi-stage builds
 - Performance improvements
 - Cross-platform builds
 - Build caching

Why use **Buildx**?
 - Modern container builds benefit from faster and optimized image creation.

### 3. Login to Docker Hub
```
- name: Login to Docker Hub
  uses: docker/login-action@v3
  with:
    username: ${{ secrets.DOCKER_USERNAME }}
    password: ${{ secrets.DOCKER_PASSWORD }}
```
The `runner` authenticates with Docker Hub using credentials stored in GitHub Secrets.

### 4. Build & Push Docker Image
```
- name: Build & Push Docker Image
  uses: docker/build-push-action@v6
  with:
    context: .
    file: ./Dockerfile
    push: true
    tags: pradeep313/urbancart:latest
    build-args: |
      VITE_API_URL=${{ secrets.VITE_API_URL }}
```
This step Builds `Docker Image`
 - It uses the `Dockerfile` in the project root
 - `context: .` sends project files to `Docker engine`
 - Tags the Image `pradeep313/urbancart:latest`
    - This tag identifies:
        - Docker Hub username
        - repository name
        - version tag
 - Pushes Image to `Docker Hub`
 - Because `push: true`, the image is uploaded after build.

##### Build Arguments
```
VITE_API_URL=${{ secrets.VITE_API_URL }}
```
This injects environment variables during build time.

Why **Build arguments** matter? <br>
Frontend apps often need API endpoints at build time.
Secrets keep these values secure.

### 5. Trigger Render Deployment
```
- name: Trigger Render Deployment
  run: curl -X POST "${{ secrets.RENDER_DEPLOY_HOOK }}"
```
 - This sends an `HTTP POST` request to Render using a deploy hook.

What is a **Deploy Hook**?<br>
A secure URL provided by `Render` that triggers a redeploy when called.

## Deployment Flow
 #### 1. Render receives webhook request
 #### 2. Render pulls the latest Docker image
 #### 3. Render restarts the service
 #### 4. Updated application goes live 
