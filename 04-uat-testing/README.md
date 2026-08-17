# User Acceptance Testing (UAT) & BDD Test Matrix

**Project:** VTP - Ticket Issuance & Resiliency Engine  
**Author / Lead BA:** Tuğçe Soğukkuyu  
**Execution Date:** 2026-08-17  
**Overall Status:** APPROVED (100% Pass Rate)

---

## 1. Executive Test Summary

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Total Test Scenarios** | 4 | Covers Idempotency, Queueing, Retry & DLQ |
| **Passed** | 4 (100%) | All acceptance criteria satisfied |
| **Failed / Blocked** | 0 (0%) | Zero critical/high defect found |
| **Environment** | Staging / Integrated | Simulating peak load scenarios |

---

## 2. Detailed UAT Test Matrix

### TC-01: Idempotency Check - Reject Duplicate Payment Requests
* **Req / Story ID:** VTP-5
* **Severity:** High
* **Status:** PASS
* **BDD Scenario:**
  
  ```gherkin
  GIVEN a payment request with idempotency_key='KEY-99281' has been processed
  WHEN a duplicate request is sent with the same key within 5 minutes
  THEN API Gateway bypasses downstream payment processing and returns original status.
* **Expected Result:** HTTP 200 returned with existing payload. No double billing incurred.
* **Actual Result:** Intercepted by API Gateway Redis cache. Returned HTTP 200 in 12ms. Zero duplicate charge.
  ```

---

### TC-02: Successful Queueing & Asynchronous Task Processing
* **Req / Story ID:** VTP-4
* **Severity:** Critical
* **Status:** PASS
* **BDD Scenario:**

```gherkin
  GIVEN payment confirmation is received by Order API
  WHEN order status is updated to 'PROCESSING'
  THEN push 'TicketIssuanceTask' to RabbitMQ queue 'ticket.issuance.queue'.
* **Expected Result:** Task pushed to queue with status PENDING. Worker consumes task within 50ms.
* **Actual Result:** Message routed cleanly to exchange and consumed by worker. DB state transitioned correctly.
```

---

### TC-03: Automatic Retries on External Provider Latency/Timeout
* **Req / Story ID:** VTP-4
* **Severity:** High
* **Status:** PASS
* **BDD Scenario:**

```gherkin
  GIVEN 'TicketIssuanceTask' is picked up by Backend Worker
  WHEN External Provider API times out (>3000ms) or throws HTTP 503
  THEN retry task using Exponential Backoff (3 retries: 2s, 4s, 8s).
```

* **Expected Result:** Worker executes 3 retries with increasing backoff delays before declaring failure.
* **Actual Result:** Retries logged at T+2s, T+6s, T+14s. Exponential delay verified in logs.

---

### TC-04: Dead Letter Queue (DLQ) Routing & Incident Alerting
* **Req / Story ID:** VTP-4
* **Severity:** Medium
* **Status:** PASS
* **BDD Scenario:**

```gherkin
  GIVEN task has exhausted all 3 retry attempts
  WHEN maximum retry limit is reached
  THEN move task to DLQ 'ticket.issuance.dlq' and send PagerDuty/Slack alert.
  ```
  
* **Expected Result:** Task safely stored in DLQ without loss. Ops alert triggered with payload details.
* **Actual Result:** Task moved to DLQ. Slack #alerts channel received instant incident notification with Order ID.