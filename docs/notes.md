# TaskTrack API - Setup & Deployment Notes

## Overview
This repository contains the full source code and setup for the TaskTrack API service, fully containerized using Docker and Node.js.

## Technical Details
- **Base Image:** Node.js (v20-alpine)
- **Environment:** Containerized environment isolated via `.dockerignore`
- **Build & Run Commands:**
  ```bash
  docker build -t tasktrack-api .
  docker run -p 3000:3000 tasktrack-api

  ## VPS Deployment Summary (iximiuz Labs)

- **Target Host:** `docker-01` on **iximiuz Labs** (ephemeral Docker playground over `HTTP` on port `3000`)
- **Health Check URL:** `http://6b0ce84c3312a88440e30782-81202e.node-eu-13e2.iximiuz.com/health`
- **Notes:** Playground session URLs are temporary while the lab is active; re-run `docker build` and `docker run` in a fresh session if needed.