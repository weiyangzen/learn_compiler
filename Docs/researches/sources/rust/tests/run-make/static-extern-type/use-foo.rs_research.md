# Research: sources/rust/tests/run-make/static-extern-type/use-foo.rs

## Purpose
This Rust source fixture participates in the `static-extern-type` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 14 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `bar`, `main`.
- Named types/constants/statics include `Foo`, `FOO`.
- Macro invocations visible in the file include `assert_eq!`.

## Control Flow
- Runtime starts at `main`, which usually delegates to fixture functions or performs a small assertion/link check.
- Extern blocks cross the Rust/native boundary and make link-time symbol resolution part of the flow.
- Macro expansion is part of the effective flow through `assert_eq!`.

## Dependencies
- No explicit dependencies are declared in the file; its role is as a standalone fixture compiled or read by the local harness.

## Integration Points
- This file integrates with the `static-extern-type` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.
- Unsafe/extern declarations rely on exact ABI and symbol spelling; mismatches surface as link or runtime failures.
- Feature-gated code is intentionally unstable and may need harness updates as compiler gates evolve.

## Test/Build Signals
- Successful binary compilation/linking and any runtime assertion in `main` are the relevant signals.
