# Capability discovery questions

These questions identify evidence needed to validate IndustrialTelemetryMesh. They are intentionally open and do not prescribe a package, SDK, adapter, service, architecture, or implementation.

## Ownership and consumers

1. Who is the accountable maintainer for this shared telemetry capability?
2. Which concrete products or repositories need these connectivity and normalization capabilities today?
3. Which consumers have explicitly confirmed that they would adopt a shared contract?
4. Which device and telemetry workflows are genuinely common across those consumers?
5. What maintenance commitment can the canonical owner make?

## Device connectivity and protocol needs

6. Which device types and industrial systems are required by confirmed consumers?
7. Which protocols and payload conventions are currently in use?
8. Which source adapters are genuinely reusable?
9. How are connection failures, retries, disconnections, and delayed observations handled today?
10. What edge-connectivity conditions must be supported?

## Time-series semantics and normalization

11. Which timestamp semantics are required: event time, source time, ingestion time, or others?
12. How are time zones, clock drift, ordering, and delayed observations handled?
13. Which units and measurement semantics must be normalized?
14. How should the original value and source unit remain traceable?
15. How are duplicate, out-of-order, malformed, stale, or missing observations represented?

## Asset identity and quality

16. Which asset identity conventions are shared by the confirmed consumers?
17. How are ambiguous or conflicting source-to-asset mappings handled?
18. Which quality flags and validation outcomes are required?
19. How should provenance and normalization transformations be traced?
20. What evidence is needed before a normalized observation is trusted by a consumer?

## Retention, security, and governance

21. Who owns and authorizes each device and telemetry source?
22. What authentication and access-control expectations apply?
23. Which customer, facility, tenant, and asset boundaries must be preserved?
24. What retention, deletion, correction, and audit requirements apply?
25. Which operational telemetry or facility metadata is commercially sensitive?
26. How should missing, unauthorized, or degraded sources fail explicitly?

## Contracts and distribution

27. What stable versioned contract is shared by the confirmed consumers?
28. Which supported runtimes and dependency policies are required?
29. What compatibility and deprecation expectations do consumers require?
30. What consumer-facing conformance fixtures and acceptance tests are needed?
31. Is a package, SDK, adapter, service, or another form the smallest suitable distribution?
32. What evidence would justify a separately deployed service rather than a reusable component?

## Consumer-owned responsibilities

33. Which diagnosis, control, domain policy, and regulated outcomes must remain with consumers?
34. How should consumers receive telemetry without assuming that this capability interprets or authorizes operational actions?
35. Which responsibilities should explicitly remain outside the shared contract?

## Evidence needed before stronger claims

Before documenting a stable shared contract or adoption claim, obtain:
- Explicit maintainer and consumer confirmation.
- Representative device and telemetry workflows.
- A repeatable conformance test suite with authorized fixtures.
- Documented timestamp, unit, asset identity, quality, and provenance semantics.
- A compatibility and deprecation policy.
- Security, data rights, retention, and edge-connectivity review.

Until then, ownership, consumers, stable contracts, and distribution remain unresolved.
