# Requirements: skillkit

Contract-level requirements. Measurement requirements follow the estate
measurement standard (MS-1..MS-12): every crate declares its blast-radius
tier, and "not measured" is only allowed when documented here.

## Measurement tier (MS-1)

| Crate | Tier | Why | N/A items |
|-------|------|-----|-----------|
| skillkit | T2 | skill tooling CLI and umbrella crate | MS-5, MS-6, MS-8, MS-12: no hot path, service, numeric output or telemetry |
| skillkit-core | T2 | strict SKILL.md parser and linter | MS-5, MS-6, MS-7, MS-8, MS-12: no hot path, service, binary, numeric output or telemetry |
| skillkit-store | T2 | content-addressed SKILLPACK storage | MS-5, MS-6, MS-7, MS-8, MS-12: no hot path, service, binary, numeric output or telemetry |
