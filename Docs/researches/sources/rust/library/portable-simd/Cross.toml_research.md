# Research: sources/rust/library/portable-simd/Cross.toml

## Purpose
This configuration customizes `cross` builds for portable-simd by forwarding the property-test case count into containerized test environments.

## Important APIs/Data Structures
The file defines `[build.env]` with `passthrough = ["PROPTEST_CASES"]`.

## Control Flow
When `cross test` runs, `cross` reads this file and passes the host `PROPTEST_CASES` environment variable into the build container. The CI workflow sets a lower value for cross tests to keep emulated target runs bounded.

## Dependencies
The file depends on the `cross` tool's TOML schema and on tests honoring `PROPTEST_CASES` through proptest configuration.

## Integration Points
It integrates directly with the `cross-tests` job in `.github/workflows/ci.yml`, which sets `PROPTEST_CASES: 16` and invokes `cross test` for multiple non-host architectures.

## Risks
If this passthrough is removed, cross tests may run with default property-test counts and become slower or less predictable. If the variable name changes in tests or CI, this file would stop having an effect.

## Test/Build Signals
The practical signal is `cross test --target ...` running with the intended property-test case count in CI.
