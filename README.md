# DevOps Assignment - Simple Static Web App

This repository contains a tiny static web app (3 HTML pages) used for learning Git/GitHub and Docker.

How to run locally (without Docker):
- Open `index.html` in a browser.

How to run with Docker:
- Build: `docker build -t <dockerhub-username>/simple-webapp:latest .`
- Run: `docker run -p 8080:8080 <dockerhub-username>/simple-webapp:latest`
- Visit: `http://localhost:8080/index.html`
