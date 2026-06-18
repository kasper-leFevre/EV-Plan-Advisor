Architecture

Repository Overview

clever-reimbursement-estimator

Responsibilities:

* Business logic
* Calculation engine
* Forecast engine
* Historical calculations
* Public API application code
* Cloudflare Worker runtime code for the estimator API

Must not contain:

* Home Assistant code
* Terraform
* Cloudflare resource configuration
* Deployment infrastructure configuration

⸻

home-assistant-clever-reimbursement

Responsibilities:

* Home Assistant integration
* Sensors
* Config flow
* Diagnostics
* API client

Must not contain:

* Calculation logic

All reimbursement calculations must originate from clever-reimbursement-estimator.

⸻

clever-reimbursement-infra

Responsibilities:

* Terraform
* Cloudflare resource configuration
* DNS
* KV
* CI/CD deployment

Must not contain:

* Business logic
* Public API application logic
* Home Assistant code

⸻

High-Level Architecture

                ┌────────────────────────┐
                │ Clever Published Rules │
                └────────────┬───────────┘
                             │
                ┌────────────▼───────────┐
                │ Calculation Engine     │
                │ clever-reimbursement   │
                │ estimator              │
                └────────────┬───────────┘
                             │
                ┌────────────▼───────────┐
                │ Cloudflare Worker API  │
                └────────────┬───────────┘
                             │
            ┌────────────────┼────────────────┐
            │                │                │
            ▼                ▼                ▼
     Home Assistant    Dashboards      Future Apps

⸻

Deployment Model

GitHub
↓
GitHub Actions
↓
Terraform
↓
Cloudflare

Infrastructure is managed using GitOps principles.

The estimator repository owns the Worker application code. The infrastructure
repository owns the Terraform and Cloudflare resource configuration that deploys
and operates it.

⸻

Data Storage

Preferred storage:

* Cloudflare KV

Avoid databases unless absolutely necessary.

The project should remain operational within Cloudflare’s free tier whenever possible.
