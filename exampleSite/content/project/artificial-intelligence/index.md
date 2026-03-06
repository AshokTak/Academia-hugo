---
title: Real-Time Fraud Detection Pipeline
summary: Implemented a Kafka + Spark streaming pipeline to score transactions in near real time.
tags:
- Streaming
- Kafka
- AI/ML
date: "2024-10-01T00:00:00Z"

# Optional external URL for project (replaces project detail page).
external_link: ""

image:
  caption: Event-driven fraud scoring workflow
  focal_point: Smart
---

Engineered an event-driven pipeline that ingests transaction events from Kafka, performs feature enrichment in Spark Structured Streaming, and applies model inference for risk scoring.

Highlights:

- Reduced fraud signal latency from hours to seconds.
- Added dead-letter handling and replay strategies for operational resilience.
- Published actionable risk scores to downstream alerting and case-management systems.
