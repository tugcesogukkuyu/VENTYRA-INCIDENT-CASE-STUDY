# VTP - Ticket Issuance & Resiliency Engine

**Author:** Tuğçe Soğukkuyu  
**Role:** Lead Business Analyst / Solution Architect  
**Project Date:** August 2026  
**Status:** Completed & Approved  

---

## Executive Summary

During peak traffic on August 8, 2026, the Ticketing System experienced a high-severity production incident where **63 customer payments were successfully processed without generating corresponding orders or issuing tickets**. 

This portfolio project documents the end-to-end IT Business Analysis lifecycle—from initial incident triage, root cause analysis, and technical solution architecture to Jira user story splitting, sequence modeling, and UAT test execution.

---

## System Architecture & Technical Improvements

To solve data inconsistency and downstream API failure issues, two critical architectural mechanisms were introduced:

1. **Idempotency Layer (API Gateway & Redis):** Prevents double-billing caused by aggressive user retries or duplicate network requests within a 5-minute window.
2. **Asynchronous Messaging & Retry Engine (RabbitMQ & DLQ):** Decouples order confirmation from external ticketing service latency. Failed issuing requests are retried up to 3 times using **Exponential Backoff** before routing to a **Dead Letter Queue (DLQ)** with operational alerting.

---

## Repository Structure & Deliverables

The portfolio deliverables are organized into 4 distinct phases matching the exact repository tree below:

```
VENTYRA-INCIDENT-CASE-STUDY/
├── 01-incident-and-requirements/
│   └── VTP-Incident-Analysis-and-Triage.pdf
├── 02-process-diagrams/
│   ├── VTP-AsIs-Business-Flowchart.png
│   ├── VTP-AsIs-Sequence-Diagram.png
│   └── VTP-ToBe-Sequence-Diagram.png
├── 03-jira-artifacts/
│   ├── VTP-Jira-Board-View.png
│   ├── VTP-Jira-Epic-Detail.png
│   ├── VTP-Jira-Incident-Detail.png
│   ├── VTP-Jira-UserStory-Idempotency.png
│   └── VTP-Jira-UserStory-Retry.png
├── 04-uat-testing/
│   ├── README.md
│   ├── UAT-Test-Matrix-Sample.xlsx
│   └── UAT-Test-Matrix.pdf
└── README.md
```

---

## Jira Epic & Story Structure

The solution was structured in Jira under **Epic VTP-3** (*Payment-Order-Ticket Resiliency and Asynchronous Queue Architecture*):

* **VTP-2 (Incident):** Production Incident Ticket (63 Unissued Tickets)
* **VTP-3 (Epic):** Core Resiliency Architecture Scope
* **VTP-4 (User Story):** Asynchronous Ticket Issuance & Retry Mechanism (RabbitMQ & DLQ)
* **VTP-5 (User Story):** Idempotent Payment & Order API Endpoint Configuration (Redis Cache)

---

## Key Acceptance Criteria (BDD / Gherkin)

### Story Splitting & Test Coverage Highlights

* **Idempotency Gate (VTP-5):**
```gherkin
  GIVEN a payment request with idempotency_key='KEY-99281' has been processed  
  WHEN a duplicate request is sent with the same key within 5 minutes  
  THEN API Gateway bypasses downstream payment processing and returns original status.
  ```

* **Exponential Backoff & Retry (VTP-4):**
```gherkin
  GIVEN 'TicketIssuanceTask' is picked up by Backend Worker  
  WHEN External Provider API times out (>3000ms) or throws HTTP 503  
  THEN retry task using Exponential Backoff (3 retries: 2s, 4s, 8s).
  ```

---

## Acceptance & Quality Sign-Off

* **Total UAT Test Cases:** 4
* **Pass Rate:** 100% (4 Passed, 0 Failed)
* **Lead QA / Business Analyst Sign-off:** Approved by Tuğçe Soğukkuyu