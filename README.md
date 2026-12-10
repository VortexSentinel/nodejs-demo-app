# Node.js CI/CD Pipeline

## Project Overview
This project demonstrates an automated CI/CD pipeline using GitHub Actions and Docker.

## Technologies Used
- Node.js
- Express.js
- GitHub Actions
- Docker
- Docker Hub

## CI/CD Workflow
1. Push code to GitHub
2. Install dependencies
3. Run automated tests
4. Build Docker image
5. Push image to Docker Hub

## Run Locally
npm install
npm start

## Docker
docker build -t nodejs-demo-app .
docker run -p 3000:3000 nodejs-demo-app

## Published Image
docker pull vortexsentineld/nodejs-demo-app:latest

## Conclusion
Successfully implemented a CI/CD pipeline using GitHub Actions.