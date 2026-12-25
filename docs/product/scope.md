# Capability scope and boundaries

## Scope statement

IndustrialTelemetryMesh explores device connectivity and industrial time-series ingestion/normalization, including protocol adapters, timestamps, units, asset identity, quality flags, retention, and edge connectivity.

This document defines capability themes and boundaries to validate. It is not a technical architecture or implementation specification.

## Included capability themes to validate

### Device connectivity and protocol adapters

- Access authorized device and industrial data sources.
- Account for source-specific protocols, payloads, and connection behavior.
- Preserve the originating device identifier and relevant connection context.
- Make unsupported, unavailable, or unauthorized sources explicit.
- Avoid selecting a protocol, vendor, runtime, or connectivity technology in this document.

### Time-series ingestion

- Ingest time-indexed telemetry observations.
- Preserve source timestamps and relevant ingestion context.
- Distinguish event time, source time, and ingestion time where required.
- Handle out-of-order, duplicate, delayed, or missing observations explicitly.
- Preserve the original value and unit when normalization is applied.

### Unit and timestamp normalization

- Make measurement units and timestamp semantics explicit.
- Support consistent interpretation across different sources where valid mappings exist.
- Preserve conversion context and limitations.
- Avoid silently treating incompatible measurements as equivalent.

### Asset identity

- Relate observations to the relevant device or industrial asset.
- Preserve source identifiers and the context needed to interpret identity mappings.
- Make ambiguous, missing, or conflicting asset relationships visible.
- Leave domain-specific asset hierarchy and business policy with consuming applications.

### Quality, provenance, and retention

- Preserve source quality flags and relevant validation outcomes.
- Retain provenance for source observations and transformations.
- Make malformed, stale, missing, or unauthorized data explicit.
- Validate retention, deletion, and audit expectations with consumers.
- Avoid presenting normalized data as more accurate than its source evidence.

### Edge connectivity

- Explore connectivity requirements for edge environments.
- Validate behavior during intermittent connectivity and delayed synchronization.
- Preserve ordering and time context where observations are buffered or forwarded.
- Avoid selecting an edge runtime, deployment topology, or synchronization protocol.

## Explicit exclusions and unresolved boundaries

- **Complete IoT application platform:** the concept is not a full IoT dashboard, device-management, or application platform.
- **Message broker:** it is not defined as a general-purpose messaging broker.
- **Diagnosis:** interpretation, diagnosis, anomaly conclusions, and domain meaning remain consumer-owned.
- **Control:** commands, actuation, and equipment control remain consumer-owned.
- **Domain policy:** industrial rules and business decisions remain consumer-owned.
- **Regulated outcomes:** consumer applications retain responsibility for regulated or consequential outcomes.
- **Distribution commitment:** package, SDK, adapter, service, or another form remains unresolved.
- **Architecture commitment:** no protocol/vendor, data schema, storage, deployment, or runtime choice is selected.

## Data quality, security, and governance requirements to validate

- Authorization and ownership for every connected device and data source.
- Authentication and access-control expectations for industrial environments.
- Customer, facility, tenant, and asset boundaries.
- Data minimization, retention, deletion, and audit requirements.
- Handling of sensitive operational telemetry and facility metadata.
- Traceability of source observations and normalization transformations.
- Explicit failure behavior for malformed, stale, missing, conflicting, or unauthorized inputs.

These are requirements to investigate, not claims that a particular compliance posture or control has been implemented.

## Open ownership and distribution questions

The canonical maintainer, concrete consumers, stable versioned contract, supported runtimes, dependency policy, compatibility and deprecation strategy, conformance fixtures, and smallest suitable distribution form remain unresolved. Validate these with actual consumer maintainers before recording decisions.
