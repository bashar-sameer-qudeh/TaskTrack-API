# TaskTrack-API

A lightweight Task Management REST API built with Node.js and Express, fully containerized using Docker.

## Tech Stack
- **Node.js** (v20)
- **Express.js**
- **Docker**

## Features & Endpoints
- `GET /health` - API health status check
- `GET /tasks` - Retrieve all tasks
- `POST /tasks` - Create a new task

## Docker Setup & Instructions

### 1. Build the Docker Image
```bash
docker build -t tasktrack-api:v1.0 .

## Production URL

- **Health Endpoint:** `http://6b0ce84c3312a88440e30782-81202e.node-eu-13e2.iximiuz.com/health`
- **Deployment Note:** Deployed on an ephemeral **iximiuz Labs** Docker playground session (`docker-01`) over plain `HTTP` on port `3000`.

## VPS Deployment Instructions

1. **Verify Git & Docker:**
   ```bash
   git --version && docker --version