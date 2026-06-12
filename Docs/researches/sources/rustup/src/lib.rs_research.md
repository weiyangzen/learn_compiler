# Research: sources/rustup/src/lib.rs

## Purpose

This is the crate root for rustup's library code. It defines proxyable tool lists, validates proxy names, maps binaries to rustup components, sets crate-level lint attributes, imports tracing macros, and declares the internal module graph.

## Important APIs and Data Structures

`TOOLS` lists binaries rustup normally proxies: `rustc`, `rustdoc`, `cargo`, debugger wrappers, RLS, clippy, and miri. `DUP_TOOLS` lists tools also commonly installed by Cargo: `rust-analyzer`, `rustfmt`, and `cargo-fmt`. `is_proxyable_tools(tool)` validates a tool name and returns a detailed error listing valid names. `component_for_bin(binary)` maps executable names, ignoring platform `EXE_SUFFIX`, to component names.

## Control Flow

Validation chains `TOOLS` and `DUP_TOOLS` and checks membership. On failure it constructs a stable quoted list of valid proxy names. `component_for_bin` strips executable suffixes and matches known binary names to their component, returning `None` for unknown binaries.

## Dependencies

It depends on `anyhow`, `itertools`, `rs_tracing`, and many crate modules including CLI, config, disk IO, dist, download, env vars, errors, install, process, settings, toolchain, test support, and utils. Optional anchors are gated on rustls and non-Android targets.

## Integration Points

Proxy creation and command dispatch rely on the tool lists. Component mapping is used by proxy/toolchain logic to diagnose missing executable components. Module declarations expose the rest of rustup internals.

## Risks

Adding/removing proxied tools requires keeping tests and installation behavior in sync. `component_for_bin` is private but central to missing-component reasoning. Error string ordering is asserted by tests.

## Test/Build Signals

The local `test_is_proxyable_tools` verifies all listed tools are accepted and an unknown tool returns the exact expected message. Crate attributes enforce no direct stdout/stderr printing outside tests.
