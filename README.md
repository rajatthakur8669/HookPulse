# HookPulse

**Completed** · This repository contains project documentation. The application source code is unpublished.

HookPulse lets a checkout service hand off an order event and finish the request even when the receiving partner is offline.

## How it works

- Java 21 virtual threads handle concurrent deliveries. Each payload carries an HMAC-SHA256 signature that the recipient can verify.
- Failed deliveries retry with exponential backoff. The dashboard shows the response code and latency for each attempt.
- When retries run out, the event moves to a dead letter queue. A developer can review its history and replay it after the endpoint recovers.

## Example

A partner returns HTTP 503 during an outage. After the initial request and three retries fail, the developer replays the event. The successful delivery appears alongside the earlier failures under the same event ID.

**Technology** — Java 21, Spring Boot, MySQL, React and Docker.

[Try the interactive example on Rajat Thakur’s portfolio](https://rajatthakur8669.github.io/#hookpulse)
