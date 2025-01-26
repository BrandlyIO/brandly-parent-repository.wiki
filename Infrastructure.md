# Infrastructure Setup

This document provides an overview of the infrastructure setup for our applications and CI/CD pipelines. Below, you'll find details on each component, including server configuration, application ports, and pipeline specifics.

---

## Application URLs and Configurations

### Backend API
- **URL:** [api.brandly-io.com](http://api.brandly-io.com)
- **Hosting Details:**
  - Runs on **port 8080** inside a Docker container (`8080:8080` mapping).
  - NGINX is used to handle HTTP and HTTPS traffic.
  - HTTP traffic is redirected to HTTPS.
- **Server:** Amazon EC2 instance running Amazon Linux 1.

### Jenkins CI/CD
- **URL:** [jenkins.brandly-io.com](http://jenkins.brandly-io.com)
- **Hosting Details:**
  - Runs on **port 8080**, **not inside Docker**.
  - NGINX is used to handle HTTP and HTTPS traffic.
  - HTTP traffic is redirected to HTTPS.
- **Server:** Amazon EC2 instance running Amazon Linux 1.

### Frontend
- **URL:** [brandly-io.com](http://brandly-io.com)
- **Hosting Details:**
  - Runs on **port 3000** inside a Docker container (`3000:3000` mapping).
  - NGINX is used to handle HTTP and HTTPS traffic.
  - HTTP traffic is redirected to HTTPS.
- **Server:** Amazon EC2 instance running Amazon Linux 1.

### Database
- **Service:** Amazon RDS
- **Usage:** Development database
- **Credentials:**
  - Stored on the backend VM for security.
  - Accessed as environment variables.

---

## Jenkins Configuration

### Overview
The Jenkins server hosts two multi-branch pipelines to manage the CI/CD workflows for the Backend and Frontend applications.

### Pipeline Details
#### Backend Pipeline
- **Name:** `Backend`
- **Stages:**
  1. Build
  2. Test
  3. Build Docker Image
  4. Deploy
- **Branch Handling:** Allows running pipelines for any branch.

#### Frontend Pipeline
- **Name:** `Frontend`
- **Stages:**
  1. Build
  2. Test
  3. Build Docker Image
  4. Deploy
- **Branch Handling:** Allows running pipelines for any branch.

### Recommendations
- It is advised to run **only one job at a time** to avoid resource conflicts.

---

## General Notes
- All applications are hosted on Amazon EC2 instances running Amazon Linux 1.
- Each instance has NGINX configured to:
  - Serve as a reverse proxy.
  - Handle HTTP-to-HTTPS redirection.
