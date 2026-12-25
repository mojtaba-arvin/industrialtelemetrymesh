# IndustrialTelemetryMesh project positioning

## One-sentence description

IndustrialTelemetryMesh describes a reusable industrial telemetry capability for device connectivity and time-series ingestion and normalization, including protocol adapters, timestamps, units, asset identity, quality flags, retention, and edge connectivity.

## Problem context

Industrial environments contain devices and systems that expose operational data through different protocols, payloads, timestamp conventions, measurement units, and asset identifiers. Downstream applications may need to interpret these observations consistently before they can use them for monitoring, analysis, or domain-specific workflows.

Without consistent source context, timestamps, units, asset identity, and quality information, consumers may misinterpret observations or duplicate connectivity and normalization work.

## Capability concept

The concept is a reusable capability boundary for device connectivity and industrial time-series ingestion/normalization. It includes protocol adapters, timestamp and unit context, asset identity, quality flags, retention, and edge connectivity as areas to validate.

Diagnosis, control, domain policy, and regulated outcomes remain consumer-owned. The actual maintainers, concrete consumers, stable contract, supported runtimes, compatibility policy, and distribution form remain unresolved.

See the [capability overview](product/overview.md), [scope and boundaries](product/scope.md), and [discovery questions](product/discovery-questions.md).

## Potential consumers

The following are hypotheses, not confirmed adopters:

- Industrial IoT platform teams.
- OT/IT integration teams.
- Device and edge-connectivity teams.
- Industrial data-platform maintainers.
- Equipment and industrial application developers.
- System integrators working across industrial devices and software.

The actual consumers, their shared workflows, and their maintenance commitments require explicit validation.

## Positioning boundaries

- Focuses on device connectivity and time-series ingestion/normalization.
- Not a complete IoT application platform or dashboard suite.
- Not a message broker.
- Not a diagnostic, predictive-maintenance, or equipment-control system.
- Diagnosis, control, domain policy, and regulated outcomes remain consumer-owned.
- Package, SDK, adapter, service, or other distribution form remains undecided.
- No protocol/vendor, data schema, architecture, deployment, implementation, or release decision is implied.

## Adjacent market

The initial competitive landscape includes ThingsBoard, EMQX, and Telegraf. These products overlap with IoT platforms, messaging/connectivity, and telemetry collection at different layers. The comparison is directional and should be validated against current first-party documentation and confirmed consumer requirements.

## GitHub repository metadata

The repository description currently identifies industrial telemetry infrastructure for device connectivity and time-series ingestion/normalization, including protocol adapters, timestamps, units, asset identity, quality flags, retention, and edge connectivity.

Suggested topics:
- `industrial-telemetry`
- `iot-platform`
- `time-series-data`
- `device-connectivity`
- `protocol-adapters`
- `edge-connectivity`
- `asset-data`

The name remains provisional and has not been legally cleared. Public metadata should not imply confirmed consumers, stable contracts, validated interoperability, or a settled distribution form.
