# Research: sources/rust/tests/incremental/split_debuginfo_cached.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on debug-info-sensitive MIR behavior. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: Check that compiling with packed Split DWARF twice succeeds. This should confirm that DWARF objects are cached as work products and available to the incremental compilation for `thorin` to pack into a DWARF package.

## Important APIs/Data Structures
- Defined items: function `foo`; function `main`.
- Function surface: `foo`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `foo`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `rustc_partition_reused`.
- Revision gates drive alternate compiler states: `rpass1`, `rpass2`.

## Dependencies
- Local modules declared: `another_module`.
- Unstable features enabled: `rustc_attrs`.

## Integration Points
- revisions: revisions:rpass1 rpass2
- compile-flags: [rpass1]compile-flags: -g -Zquery-dep-graph -Csplit-debuginfo=packed -Zsplit-dwarf-kind=split; [rpass2]compile-flags: -g -Zquery-dep-graph -Csplit-debuginfo=packed -Zsplit-dwarf-kind=split
- ignore: ignore-backends: gcc
- only: only-x86_64-unknown-linux-gnu
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: only-x86_64-unknown-linux-gnu; revisions:rpass1 rpass2; [rpass1]compile-flags: -g -Zquery-dep-graph -Csplit-debuginfo=packed -Zsplit-dwarf-kind=split; [rpass2]compile-flags: -g -Zquery-dep-graph -Csplit-debuginfo=packed -Zsplit-dwarf-kind=split; ignore-backends: gcc.
