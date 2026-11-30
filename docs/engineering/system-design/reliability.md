# Reliability & Failure Handling

Distributed systems fail partially: one dependency may be slow, one request may time out, or one region may be unreachable while the rest continues. Reliability comes from defined failure behavior, controlled recovery, and evidence from observability, not from assuming failures are rare.

## Timeouts and retries

Every remote call needs a timeout derived from the caller's latency budget. Without one, blocked calls consume connections, threads, memory, and user patience. A timeout creates uncertainty: the caller knows it stopped waiting, not whether the remote operation completed.

Retries can recover from transient failures but also multiply load and repeat side effects. Use a retry budget, bounded attempts, exponential backoff, and jitter. Coordinate retry layers so the client, API, and service do not create a retry storm.

Define which layer owns retry behavior for one logical mobile operation. UI callbacks, HTTP interceptors, repositories, API gateways, backend services, and durable workers should not independently multiply attempts. An interactive retry of a safe read, a mutation retry with an idempotency key, and durable retry after mobile process death have different constraints; ownership depends on the operation rather than one universal implementation.

```text
Mobile App -> API -> Payment Service -> timeout
```

Blindly retrying a payment can charge twice if the first request succeeded but its response was lost. Operation semantics determine whether a retry is safe. An idempotency key lets the service recognize the same logical operation:

```http
POST /payments
Idempotency-Key: <stable-request-identifier>
```

The service must atomically bind the key to the operation's outcome within an appropriate scope and retention period; reuse with a different payload should be rejected. A header alone does not provide idempotency.

## Isolation and graceful degradation

A circuit breaker stops calls to a dependency after a failure threshold, waits for a cooldown, and allows limited probes before normal traffic resumes:

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN: failures exceed threshold
    OPEN --> HALF_OPEN: cooldown
    HALF_OPEN --> CLOSED: probe succeeds
    HALF_OPEN --> OPEN: probe fails
```

It protects resources and reduces repeated calls to a failing dependency, but it needs suitable thresholds and is not required in every application process. Concurrency limits, bulkheads, and queues can isolate one overloaded dependency from unrelated work.

Graceful degradation preserves core behavior when an optional dependency fails. If recommendations are unavailable, the product may still show search and the user's saved content. A fallback must be safe and honest: stale prices or authorization decisions may be worse than an explicit error.

## Redundancy and recovery

Redundancy removes single points of failure only when replicas do not share the same failure mode. **Liveness** asks whether a process is alive enough that restarting it may help; **readiness** asks whether this instance should currently receive traffic; startup checks can protect slow initialization. Dependency health is also an important observable signal, but every readiness check should not automatically probe every downstream service. If all upstream instances become “not ready” because one shared dependency is unavailable, the policy can amplify that outage into a cascading failure. Replication improves resilience but can introduce lag and correlated configuration errors.

Design for partial success and uncertain outcomes. A multi-step workflow may need compensating action, reconciliation, or a visible pending state rather than pretending it was atomic. Recovery plans should cover restoring durable data, draining backlogs, replaying safe work, and verifying invariants.

## Observability is part of reliability

Logs, metrics, traces, and domain-level signals should answer which operation failed, where time was spent, whether retries helped, and what users experienced. Monitor latency percentiles, error rate, saturation, queue age, dependency health, and business outcomes. Alerts should lead to an actionable response rather than report every transient event.

Reliable behavior is a trade-off among availability, correctness, latency, cost, and operational complexity. Define the failure that matters, then choose the smallest mechanism that addresses it.

## See also { data-search-exclude }

- [Async Processing & Messaging](async-messaging.md)
- [Caching & Data Freshness](caching.md)
- [Offline-First Mobile Application](offline-first-mobile.md)
- [Logging and Diagnostic Data](../../tools/logging-diagnostics.md)
- [Crash Reporting and Production Monitoring](../../tools/crash-monitoring.md)
