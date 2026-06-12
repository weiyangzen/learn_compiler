# Research: sources/rust/tests/incremental/split_debuginfo_mode.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on debug-info-sensitive MIR behavior. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: This test case makes sure that changing split-debuginfo commandline options triggers a full re-compilation. We only test on x86_64-unknown-linux-gnu because there all combinations split-debuginfo settings are valid and the test is platform-independent otherwise.

## Important APIs/Data Structures
- Defined items: function `foo`; function `main`.
- Function surface: `foo`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `foo`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `rustc_partition_codegened`.
- Revision gates drive alternate compiler states: `rpass1`, `rpass2`, `rpass3`, `rpass4`.

## Dependencies
- Local modules declared: `another_module`.
- Unstable features enabled: `rustc_attrs`.

## Integration Points
- revisions: revisions:rpass1 rpass2 rpass3 rpass4
- compile-flags: [rpass1]compile-flags: -Zquery-dep-graph -Csplit-debuginfo=unpacked -Zsplit-dwarf-kind=single -Zsplit-dwarf-inlining=on; [rpass2]compile-flags: -Zquery-dep-graph -Csplit-debuginfo=packed -Zsplit-dwarf-kind=single -Zsplit-dwarf-inlining=on; [rpass3]compile-flags: -Zquery-dep-graph -Csplit-debuginfo=packed -Zsplit-dwarf-kind=split -Zsplit-dwarf-inlining=on; [rpass4]compile-flags: -Zquery-dep-graph -Csplit-debuginfo=packed -Zsplit-dwarf-kind=split -Zsplit-dwarf-inlining=off
- ignore: ignore-backends: gcc
- only: only-x86_64-unknown-linux-gnu
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: only-x86_64-unknown-linux-gnu; revisions:rpass1 rpass2 rpass3 rpass4; ignore-backends: gcc; [rpass1]compile-flags: -Zquery-dep-graph -Csplit-debuginfo=unpacked -Zsplit-dwarf-kind=single -Zsplit-dwarf-inlining=on; [rpass2]compile-flags: -Zquery-dep-graph -Csplit-debuginfo=packed -Zsplit-dwarf-kind=single -Zsplit-dwarf-inlining=on; [rpass3]compile-flags: -Zquery-dep-graph -Csplit-debuginfo=packed -Zsplit-dwarf-kind=split -Zsplit-dwarf-inlining=on; [rpass4]compile-flags: -Zquery-dep-graph -Csplit-debuginfo=packed -Zsplit-dwarf-kind=split -Zsplit-dwarf-inlining=off.
