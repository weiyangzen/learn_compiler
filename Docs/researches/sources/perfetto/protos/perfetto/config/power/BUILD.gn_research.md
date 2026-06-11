# Research: sources/perfetto/protos/perfetto/config/power/BUILD.gn

Source group: `group-007472-7df230659b7c`
Grouped report: `Docs/researches/groups/group-007472-7df230659b7c_research.md`

## `sources/perfetto/protos/perfetto/config/power/BUILD.gn`
Purpose: GN build target for generating Perfetto proto bindings from the power config schema.

Important symbols/configuration:
- Imports `../../../../gn/proto_library.gni`.
- Declares `perfetto_proto_library("@TYPE@")` with `sources = [ "android_power_config.proto" ]`.

Dependencies/integration role:
- Depends on Perfetto’s GN proto template; `@TYPE@` is a template substitution point used by the build to emit the needed variant(s) of generated proto code.
- This file is the build-system registration that makes `AndroidPowerConfig` available to generated language targets and, transitively, to the merged schema generation pipeline.

Risks:
- Very thin wrapper; main risk is build graph drift if the proto is renamed or additional power-related protos are added without updating `sources`.
- The `@TYPE@` placeholder implies this file is consumed by higher-level generation logic; misuse outside that context would fail.

Study notes:
- This pattern matches the other config directories: one GN wrapper per small proto package, minimal direct logic, centralized behavior in `proto_library.gni`.
