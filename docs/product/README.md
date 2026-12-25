# IndustrialTelemetryMesh capability documentation

This directory records the shared industrial telemetry capability concept, its boundaries, adjacent products, provisional naming status, and open discovery questions.

## Documents

- [Capability overview](overview.md) — problem context, potential consumers, and capability areas.
- [Capability scope and boundaries](scope.md) — connectivity, normalization, quality, provenance, consumer-owned diagnosis/control, and distribution questions.
- [Competitive landscape](competitive-landscape.md) — directional comparison with ThingsBoard, EMQX, and Telegraf.
- [Naming status](naming.md) — provisional working identity and outstanding checks.
- [Discovery questions](discovery-questions.md) — evidence needed to validate ownership, consumers, contracts, compatibility, conformance, and distribution.

## Current status

IndustrialTelemetryMesh is a working label for a reusable industrial telemetry capability concept. The canonical maintainer, concrete consumers, stable versioned contract, supported runtimes, compatibility policy, conformance fixtures, and distribution form remain unresolved. The documents intentionally describe capability and discovery themes rather than architecture or implementation decisions.

## Documentation principles

- Preserve source timestamps, units, asset identity, and quality context.
- Distinguish source observations from normalized or derived values.
- Keep provenance and transformation context traceable.
- Make missing, malformed, stale, and unauthorized inputs explicit.
- Keep diagnosis, control, and domain policy with consuming applications.
- Do not publish private planning metadata, internal identifiers, or unrelated project information.
