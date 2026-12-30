# HookPulse

**In development** · This repository contains the project design and roadmap. Application code will follow.

## Why replay matters

A checkout service sends an order event to a partner. The partner returns HTTP 503 for a few minutes. HookPulse is designed to keep the event available for another attempt while the checkout request completes independently.

## Proposed design

An event keeps the same identifier across attempts. Each attempt gets its own timestamp, HTTP status and latency. Once automatic retries run out, the event moves to a dead letter queue for review.

**Planned stack** — Java 21 virtual threads, Spring Boot, MySQL, React and Docker.

## Roadmap

- [ ] Accept events, persist a delivery record and acknowledge receipt.
- [ ] Sign outgoing payloads with HMAC-SHA256 and schedule retries with exponential backoff.
- [ ] Show the attempt history in a dashboard and let an operator replay a failed delivery.

## Acceptance test

Simulate three 503 responses followed by a successful replay. The event should show one delivery history with all failed attempts intact.

[Rajat Thakur · Portfolio](https://rajatthakur8669.github.io/)
