# Research: sources/rust/tests/ui/limits/vtable-try-as-dyn.rs
## Purpose
This UI test probes compiler limits around huge types, array sizes, statics, vtables, or type-length enforcement. The file comment notes: At the time of writing, vtable.rs would ICE only with debuginfo disabled, while this testcase, originally reported as #152030, would ICE even with debuginfo enabled. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include trait `Trait`, impl, fn `foo`. Relevant crate/item attributes include `feature(try_as_dyn)`.

Key declared items:
- `trait Trait`
- `impl`
- `fn foo`

## Control Flow
The file is driven by free functions and item signatures; the UI harness compiles those items even when no runtime entry point is central. The harness forces construction or mention of very large shapes so limit checks happen during type construction, layout, metadata, or code generation. The source contains 1 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `feature try_as_dyn`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to type construction, const evaluation, metadata/vtable generation, and guard rails for oversized layouts.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- very large constants or types may be expensive if limit guards regress.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 1 total; samples: `~? ERROR: values of the type `[u8; usize::MAX]` are too big for the target architecture`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
