# EV Plan Advisor

Open-source platform for helping EV owners understand and optimize charging costs, reimbursement rates and subscription economics.

Why?

Many EV owners have access to large amounts of data:

* Charging sessions
* Electricity prices
* Solar production
* Battery storage
* Reimbursement schemes
* Charging subscriptions

But very few tools help turn that data into useful financial decisions.

EV Plan Advisor aims to change that.

Vision

Help EV owners answer questions such as:

* Is my charging subscription worth it?
* What reimbursement should I expect this month?
* Which charging plan is best for me?
* When should I charge?
* How does my solar system impact charging costs?
* What is my real cost per kilometer?

Project Structure

ev-plan-advisor

Platform vision, roadmap and architecture.

clever-reimbursement-estimator

Calculation engine and public API for estimating Clever reimbursement rates.

home-assistant-clever-reimbursement

Home Assistant integration.

clever-reimbursement-infra

Infrastructure, deployment and Cloudflare configuration.

Current Focus

The first module under development is:

Clever Reimbursement Estimator

An open-source estimator that predicts Clever’s monthly reimbursement rate before the official value is published.

The estimator is based on:

* Public electricity market data
* Clever’s published methodology
* Historical validation
* Forecasted future prices

Technology

* TypeScript
* Cloudflare Workers
* Cloudflare KV
* Terraform
* GitHub Actions
* Home Assistant

Principles

* Open Source
* Transparent calculations
* API First
* GitOps
* Low operational cost

Status

Early development.

Architecture and calculation methodology are currently being defined.

Disclaimer

This project is not affiliated with Clever or any charging provider.

All estimates and recommendations are unofficial.
