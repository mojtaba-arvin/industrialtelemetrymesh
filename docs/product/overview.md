# Capability overview

## Summary

IndustrialTelemetryMesh describes a reusable industrial telemetry capability for device connectivity and time-series ingestion and normalization, including protocol adapters, timestamps, units, asset identity, quality flags, retention, and edge connectivity.

The concept aims to reduce duplicated connectivity and normalization effort across industrial applications by making the context of telemetry observations more consistent and traceable.

## Problem context

Industrial devices and systems may expose data through different protocols and payload conventions. The same operational measurement can have different names, units, timestamp semantics, asset references, and quality indicators depending on its source.

Downstream applications need enough context to interpret observations correctly. If timestamps, units, asset identity, source quality, and transformation history are missing or inconsistent, consumers may draw incorrect conclusions or build duplicate adapters and normalization logic.

## Capability concept

The concept is a reusable boundary for connecting to authorized device and industrial data sources and ingesting time-series observations with explicit normalization and quality context.

Potential capability areas include:
- Device connectivity and source-specific protocol adapters.
- Time-series ingestion and timestamp handling.
- Unit normalization and measurement semantics.
- Asset identity and source-to-asset relationships.
- Quality flags and provenance.
- Retention expectations and edge connectivity context.

These are capability themes, not a selected technical contract or implementation.

## Potential consumers

The following are hypotheses, not confirmed adopters:

- Industrial IoT platform teams.
- OT/IT integration teams.
- Device and edge-connectivity teams.
- Industrial data-platform maintainers.
- Equipment and industrial application developers.
- System integrators working across industrial devices and software.

Concrete consumers, accountable maintainers, shared workflows, and adoption commitments remain open questions.

## Capability areas to explore

- **Device connectivity:** access authorized device and industrial data sources.
- **Protocol adapters:** account for source-specific communication and payload differences.
- **Time-series ingestion:** collect observations while preserving source and time context.
- **Timestamp normalization:** distinguish event time, source time, and ingestion time where relevant.
- **Unit normalization:** preserve original units and make normalized measurement semantics explicit.
- **Asset identity:** relate observations to the correct device or industrial asset.
- **Quality flags:** preserve source quality and make malformed, missing, stale, or uncertain values visible.
- **Provenance:** retain the source and relevant transformation context.
- **Retention and edge connectivity:** validate operational requirements for telemetry retention and edge environments.

## Expected value hypotheses

Potential value to validate includes less duplicated device-connectivity work, more consistent telemetry semantics, and more reliable downstream use of industrial observations. No interoperability, ingestion performance, data quality, scalability, or productivity outcome has been measured or established.

## Consumer-owned responsibilities

Diagnosis, control, domain policy, and regulated outcomes remain consumer-owned. The capability concept does not decide what an observation means for a particular industrial process or what action should follow.

## Distribution and ownership questions

The canonical maintainer, actual consumers, stable versioned contract, supported runtimes, dependency policy, compatibility, conformance, and distribution form remain unresolved. Whether a package, SDK, adapter, service, or another form is the smallest suitable option must be validated rather than assumed.

See [Capability scope and boundaries](scope.md).
