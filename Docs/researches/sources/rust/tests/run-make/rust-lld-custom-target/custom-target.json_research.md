# Research: sources/rust/tests/run-make/rust-lld-custom-target/custom-target.json

## Purpose
This JSON file is structured test data / target specification for the `rust-lld-custom-target` run-make scenario; it supplies declarative values consumed by the harness or compiler invocation. The source is 57 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Top-level JSON keys: `arch`, `cpu`, `crt-static-respected`, `data-layout`, `dynamic-linking`, `env`, `has-rpath`, `has-thread-local`, `link-self-contained`, `linker-flavor`, `llvm-target`, `max-atomic-width`, `os`, `plt-by-default`, `position-independent-executables`, `pre-link-args`, `relro-level`, `stack-probes`, `static-position-independent-executables`, `supported-sanitizers`, `supported-split-debuginfo`, `supports-xray`, `target-family`, `target-pointer-width`.
- Notable scalar/shape values: `arch` = `x86_64`; `cpu` = `x86-64`; `crt-static-respected` = `True`; `data-layout` = `e-m:e-p270:32:32-p271:32:32-p272:64:64-i64:64-i128:128-f80:128-n8:16:32:64-S128`; `dynamic-linking` = `True`; `env` = `gnu`; `has-rpath` = `True`; `has-thread-local` = `True`; `link-self-contained` object keys components; `linker-flavor` = `gnu-lld-cc`; `llvm-target` = `x86_64-unknown-linux-gnu`; `max-atomic-width` = `64`.

## Control Flow
- There is no executable control flow. The compiler or harness reads the keys as configuration and branches according to target/spec validation rules.

## Dependencies
- Consumers depend on this JSON schema using the top-level keys listed above.

## Integration Points
- This file integrates with the `rust-lld-custom-target` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- It participates in linker selection or link-artifact validation.
- It is tied to sanitizer link/runtime coverage.
- It also touches custom target or target-spec validation paths.

## Risks
- JSON target/spec fixtures are brittle by design: key names, data layout strings, and validation diagnostics must remain aligned with compiler expectations.

## Test/Build Signals
- Successful parsing by the compiler/harness, or the expected validation failure for malformed specs, is the relevant signal.
