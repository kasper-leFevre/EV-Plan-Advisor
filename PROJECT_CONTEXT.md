EV Plan Advisor

Mission

Build the best open-source platform for helping electric vehicle owners understand, optimize and automate the financial side of EV ownership.

The platform should help users answer questions such as:

* Is my charging subscription worth it?
* Which charging plan should I choose?
* How much reimbursement should I expect?
* What is my actual charging cost?
* How much does solar production impact my EV economy?
* When should I charge?
* How can I automate this in Home Assistant?

The platform should be transparent, auditable and community-driven.

⸻

Vision

Most EV owners have access to large amounts of energy and charging data but very little insight.

The goal of EV Plan Advisor is to turn raw data into actionable recommendations.

The platform should eventually be capable of:

* Estimating reimbursement rates
* Calculating charging ROI
* Comparing charging subscriptions
* Forecasting future charging costs
* Optimizing charging schedules
* Integrating with Home Assistant
* Supporting solar and battery systems
* Providing personalized charging recommendations

⸻

Project Philosophy

Open Source First

All calculations should be transparent.

Users should be able to inspect and verify how results are produced.

No hidden algorithms.

No black boxes.

⸻

API First

Business logic should live in APIs and reusable services.

Integrations should consume APIs rather than reimplementing logic.

This ensures:

* Consistency
* Maintainability
* Reusability

⸻

Platform First

The goal is not to build a single integration.

The goal is to build a platform.

Individual integrations and tools are consumers of the platform.

⸻

Data Driven

Every recommendation should be based on measurable data.

Assumptions must be documented.

Unknowns must be tracked explicitly.

Estimates should always include confidence indicators.

⸻

GitOps and Automation

Infrastructure should be managed through:

* Terraform
* GitHub Actions
* Version Control

Manual deployment should be avoided whenever possible.

⸻

Cost Awareness

Infrastructure should remain inexpensive.

Target operating cost:

0 DKK/month

Cloudflare free tier should be used whenever practical.

⸻

Repository Structure

ev-plan-advisor

Platform repository.

Contains:

* Vision
* Strategy
* Roadmaps
* Architecture
* Shared documentation
* Decision records

This repository defines what the platform is trying to achieve.

⸻

clever-reimbursement-estimator

Provides:

* Reimbursement calculation engine
* Forecast engine
* Public API
* Historical validation

This repository is the source of truth for reimbursement calculations.

⸻

home-assistant-clever-reimbursement

Provides:

* Home Assistant integration
* Sensors
* Diagnostics
* API client

This repository consumes data from the estimator API.

No reimbursement calculations should exist here.

⸻

clever-reimbursement-infra

Provides:

* Terraform
* Cloudflare configuration
* DNS
* KV
* CI/CD

This repository manages production infrastructure.

⸻

Current Product Modules

Module 1

Clever Reimbursement Estimator

Purpose:

Estimate Clever’s monthly reimbursement rate before Clever publishes the official value.

Status:

Active Development

⸻

Planned Product Modules

Module 2

ROI Engine

Purpose:

Calculate actual financial impact of charging subscriptions.

Examples:

* Clever One
* Clever Box
* Future subscription models

⸻

Module 3

Charging Analytics

Purpose:

Analyze charging behaviour and charging economics.

⸻

Module 4

Plan Advisor

Purpose:

Recommend charging plans based on usage patterns.

⸻

Module 5

Solar and Battery Integration

Purpose:

Incorporate:

* Solar production
* Home batteries
* Export compensation
* Self-consumption

into charging economics.

⸻

Module 6

Home Assistant Ecosystem

Purpose:

Provide first-class Home Assistant integrations and dashboards.

⸻

Success Criteria

The platform should eventually allow an EV owner to answer:

“What is the financially optimal way for me to charge my vehicle?”

using real-world data rather than assumptions.

⸻

Long-Term Goal

Become the leading open-source platform for EV charging economics, reimbursement analysis and charging plan optimization in Denmark.

The Clever Reimbursement Estimator is the first step toward that vision.