# Research: sources/rust/tests/ui/limits/huge-enum.rs
## Purpose
This UI test probes compiler limits around huge types, array sizes, statics, vtables, or type-length enforcement. The file comment notes: FIXME(#61117): Remove revisions once x86_64-gnu-debug CI job sets rust.debuginfo-level-tests=2 NOTE: The .stderr for both revisions shall be identical. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include type `BIG`, type `BIG`, fn `main`. Relevant crate/item attributes include `cfg(target_pointer_width = "32")`, `cfg(target_pointer_width = "64")`.

Key declared items:
- `type BIG`
- `type BIG`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The harness forces construction or mention of very large shapes so limit checks happen during type construction, layout, metadata, or code generation. The source contains 2 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- No explicit `use`, `extern crate`, `aux-build`, or feature dependency was found in this source file.

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to type construction, const evaluation, metadata/vtable generation, and guard rails for oversized layouts.

## Risks
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- very large constants or types may be expensive if limit guards regress.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 2 total; samples: `NOTE: The .stderr for both revisions shall be identical.`; `~^ ERROR are too big for the target architecture`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
