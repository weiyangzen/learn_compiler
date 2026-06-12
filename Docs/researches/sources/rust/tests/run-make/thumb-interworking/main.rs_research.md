# Research: sources/rust/tests/run-make/thumb-interworking/main.rs

## Purpose
This binary entry point fixture participates in the `thumb-interworking` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 118 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `entry`, `arm`, `thumb`, `thumb_normalfn`, `thumb_nakedfn`, `arm_normalfn`, `arm_nakedfn`.
- Imports or extern crates visible in the file: `minicore`, `minicore::*`.
- Compiler/test-facing attributes include `unsafe(no_mangle)`, `instruction_set(arm::t32)`, `unsafe(naked)`, `instruction_set(arm::a32)`.
- Macro invocations visible in the file include `asm!`, `global_asm!`, `naked_asm!`.

## Control Flow
- Control enters through the declared Rust item(s) `entry`, `arm`, `thumb`, `thumb_normalfn`, `thumb_nakedfn`, `arm_normalfn`, `arm_nakedfn`, either from the harness, rustdoc, the linker, doctests, or another listed fixture.
- Extern blocks cross the Rust/native boundary and make link-time symbol resolution part of the flow.
- Macro expansion is part of the effective flow through `asm!`, `global_asm!`, `naked_asm!`.

## Dependencies
- Rust imports/extern crates: `minicore`, `minicore::*`.
- Compiler behavior is influenced by attributes such as `unsafe(no_mangle)`, `instruction_set(arm::t32)`, `unsafe(naked)`, `instruction_set(arm::a32)`.

## Integration Points
- This file integrates with the `thumb-interworking` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.
- Unsafe/extern declarations rely on exact ABI and symbol spelling; mismatches surface as link or runtime failures.
- Feature-gated code is intentionally unstable and may need harness updates as compiler gates evolve.

## Test/Build Signals
- Successful compilation, rustdoc rendering, metadata emission, or symbol inspection by the harness is the relevant signal.
