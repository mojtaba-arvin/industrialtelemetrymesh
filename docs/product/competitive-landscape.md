# Competitive landscape

## Purpose and limitations

This is a directional view of products with adjacent IoT platform, messaging/connectivity, and telemetry collection capabilities. It is not a feature-by-feature audit, a procurement recommendation, or evidence that IndustrialTelemetryMesh has achieved differentiation.

The products operate at different layers. Current capabilities and packaging should be rechecked against first-party documentation and confirmed consumer needs before making detailed comparisons.

## Relevant products

| Product | Public positioning relevant to this space | Overlap to consider | Questions for IndustrialTelemetryMesh |
|---|---|---|---|
| [ThingsBoard](https://thingsboard.io/) | Open-source IoT platform with device connectivity and telemetry capabilities. | Device data ingestion, telemetry handling, and IoT application workflows. | What reusable ingestion/normalization boundary is required beyond a complete IoT application platform? |
| [EMQX](https://www.emqx.com/) | MQTT messaging and IoT connectivity platform. | Device connectivity and telemetry transport. | Which timestamp, unit, asset-identity, quality, and retention concerns sit beyond a message broker? |
| [Telegraf](https://github.com/influxdata/telegraf) | Plugin-driven metrics and telemetry collection agent. | Collection plugins and telemetry ingestion. | Which industrial asset and normalization requirements are not covered by a collection agent alone? |

## Positioning hypotheses to test

- A reusable connectivity and normalization capability may reduce duplicated work across consuming applications.
- Explicit timestamps, units, asset identity, quality flags, and provenance may improve downstream interpretation.
- Edge-connectivity and retention requirements may be shared across multiple consumers.
- Diagnosis, control, and domain policy should remain with consuming applications.

These are hypotheses, not established advantages or claims of feature parity.

## Required validation

- Identify concrete consumer teams and their current device-connectivity workflows.
- Compare actual telemetry sources, normalization needs, and asset-identity requirements.
- Determine which capability is shared across consumers and which is domain-specific.
- Validate supported runtimes, contract expectations, compatibility, and conformance needs.
- Recheck current first-party documentation before making detailed competitive claims.

## Sources

- [ThingsBoard — official website](https://thingsboard.io/)
- [EMQX — official website](https://www.emqx.com/)
- [Telegraf — official repository](https://github.com/influxdata/telegraf)
