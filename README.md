cat > README.md << 'EOF'
# Node.js CI/CD Pipeline with GitHub Actions

## What I did
- Built a simple Express app with automated tests (Jest + Supertest)
- Wrote a Dockerfile to containerize the app
- Created a GitHub Actions workflow (`.github/workflows/main.yml`) that runs on every push to `main`:
  1. **test** job: installs dependencies and runs the tests
  2. **build-and-push** job: builds the Docker image and pushes it to Docker Hub
- Stored Docker Hub credentials securely using GitHub Secrets

## Tools
GitHub, GitHub Actions, Node.js, Docker, Docker Hub

## Pipeline flow
Push to main -> test -> build Docker image -> push to Docker Hub

## Run the image
docker pull minaakram/nodejs-cicd-task:latest
docker run -p 3000:3000 minaakram/nodejs-cicd-task:latest

## Screenshots
See the `screenshots/` folder.
EOF
