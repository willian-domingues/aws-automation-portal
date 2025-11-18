Cloud Automation Portal

A modular frontend platform for triggering and managing multi-cloud provisioning workflows across AWS, Azure, and GCP.
Designed to function as an internal automation layer similar to platform-engineering portals used in high-performance DevOps/SRE organizations.

The goal: standardize infrastructure, accelerate provisioning, and centralize automation with auditability and control.
1. Overview

The Cloud Automation Portal provides:

    A unified UI for provisioning cloud resources

    A service catalog representing infrastructure modules

    API-driven workflows that execute Terraform, Pulumi, or custom automation jobs

    Status tracking, logs, and job history

    A modular architecture to add new services with minimal overhead

This project mirrors the internal “developer self-service portals” used by mature engineering organizations.
2. Features

    Multi-cloud service catalog (AWS / Azure / GCP)

    Workflow execution UI for provisioning requests

    Integration with automation backends (Terraform runners, pipelines, or internal APIs)

    Real-time status updates (polling or WebSockets)

    Job history with logs

    Extensible architecture for adding new automation items

    Optional authentication (JWT or OAuth2)

    Dark/light mode UI (optional)

3. Tech Stack

Frontend

    React

    TypeScript

    Next.js

    TailwindCSS

    Zustand or Redux (state management)

    Axios or Fetch for API calls

Backend (optional/recommended)

    FastAPI / Node.js / Go

    Webhook handler for automation results

    API gateway for cloud providers or runners

Infrastructure

    Docker

    Terraform

    GitHub Actions for CI/CD

Cloud Providers

    AWS

    Azure

    GCP

4. Architecture

+-----------------------+
|   Cloud Automation    |
|        Portal         |
|     (Frontend UI)     |
+----------+------------+
           |
           v
+---------------------------+
|     Automation Backend    |
|  (FastAPI/Node/Go API)    |
+-----------+---------------+
            |
            v
+---------------------------+
|   Provisioning Engines    |
|  (Terraform/Pulumi/CI)    |
+-----------+---------------+
            |
            v
+---------------------------+
|  Cloud Providers (AWS/…)  |
+---------------------------+

Workflow Summary:

    User selects a service from the catalog

    UI sends a request to the automation backend

    Backend triggers Terraform/Pulumi/job runners

    Backend returns job ID

    UI tracks job status through /status/:id

    Logs and history are displayed in the portal

5. Getting Started
Prerequisites

    Node.js >= 18

    pnpm / npm / yarn

    Optional: running backend API

    .env with API base URL

Installation

git clone <repo>
cd cloud-automation-portal
npm install
npm run dev

6. Configuration

Create a .env.local file:

NEXT_PUBLIC_API_URL=http://localhost:8080
AUTH_ENABLED=true

If using authentication:

NEXT_PUBLIC_AUTH_PROVIDER=oauth
NEXT_PUBLIC_AUTH_CLIENT_ID=<client-id>

Cloud provider details (handled in backend):

AWS_REGION=us-east-1
AZURE_SUBSCRIPTION_ID=...
GCP_PROJECT_ID=...

7. Usage
Triggering a Workflow

    Open the service catalog

    Select a cloud provider module

    Fill in required inputs

    Submit the request

    Track execution in the "Jobs" page

Adding a New Service Item

Create a new JSON descriptor in:

/services/catalog/<cloud>/<service>.json

Example:

{
  "id": "aws_s3_bucket",
  "label": "AWS S3 Bucket",
  "inputs": [
    { "name": "bucket_name", "type": "string", "required": true }
  ],
  "apiEndpoint": "/aws/s3/provision"
}

Viewing Job Status

The UI polls:

GET /jobs/:id

Backend returns:

    status

    logs

    timestamps

    output artifacts

8. Development Guide
Directory Structure

/src
  /components
  /pages
  /services
  /hooks
  /lib
  /styles

Code Style

    TypeScript strict mode

    ESLint + Prettier

    Functional components

    Clean separation of UI and business logic

Testing

    Jest

    React Testing Library

    CI runs automatically on PRs

9. Roadmap

Short-term

    Add multi-cloud catalog

    Implement job history with persistence

    Add OAuth2 authentication

Mid-term

    RBAC (admin / engineer / viewer roles)

    WebSocket real-time updates

    Upload TF variable files

Long-term

    Multitenancy

    Self-service environment creation

    Internal CLI companion

    Plugin system for third-party automations

10. License

MIT.
11. Contributing

    Fork → branch → PR

    Keep PRs small and focused

    Follow coding standards
