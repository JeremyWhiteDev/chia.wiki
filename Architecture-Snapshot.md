# Architecture of Chia

Chia was built to be run in the cloud. It is a multi-container application built with portability in mind: easily running locally, on a single server, or in a serverless environment.

## Technologies Used
- Google Cloud Compute Engine - Cloud Provider VM
- Github Actions -  CI/CD Pipeline 
- Docker -  Containerization through
- MySQL 8.0
- Go Web Application - File Server/REST API
- HTMX - Frontend Library supporting powerful interactions directly in html markup
- TailwindCSS - CSS Library

## Application Architecture Overview

The production release of Chia is running on a single GCP server. The architecture for the runtime environment is simple:

<img width="881" alt="Screen Shot 2024-06-29 at 7 55 12 PM" src="https://github.com/JeremyWhiteDev/chia/assets/107286368/a0f83a53-17f8-4cab-bea3-f9a4878a2b9f">

<br />
<br />

The Go web app container is the heart of the backend environment, and serves up templated assets for the frontend UI. HTMX drives the more interactive parts of the frontend, and TailwindCSS is used to support the frontend styling. All user data is persisted in the local MySQL Volume, and user data is managed via the REST API inside the Go Web App.

