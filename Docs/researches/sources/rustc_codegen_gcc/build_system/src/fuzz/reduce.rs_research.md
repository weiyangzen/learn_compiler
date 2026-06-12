# Research: sources/rustc_codegen_gcc/build_system/src/fuzz/reduce.rs

## Purpose
This reducer shrinks rustlantis MIR-like reproducer files while preserving a GCC-vs-LLVM runtime mismatch. It performs domain-specific reductions before saving the final reduced source back to the input path.

## Important APIs/Data Structures
The public entry point is `pub(super) fn reduce(path)`. Core helpers are `save_reduction`, `test_reduction`, `remove_dump_var`, `remove_fn_calls`, `remove_fns`, `remove_dup_assign`, `match_to_goto`, `block_abort`, `remove_block`, and `linearize_cf`. Files are represented as `Vec<String>` split with newline retention. Validation uses the parent module's `ResultCache` and `test_cached`.

## Control Flow
`reduce` reads the file, removes unnecessary `dump_var` calls with uncached validation, fills a result cache once the input is known to reproduce, then runs transformations in order: replace function calls, remove functions, remove duplicate assignments, remove empty lines, convert matches to gotos, abort blocks, remove blocks, and linearize control flow. Each pass writes an intermediate snapshot with a stage-specific extension, and the final source overwrites the original path.

## Dependencies
It depends on `super::test_cached`, which compiles and runs sources with GCC and LLVM. It also depends on rustlantis output conventions: `dump_var`, `bbN = {`, `Goto(bbN)`, `Call(... ReturnTo(...))`, and `#[custom_mir(...)]` textual patterns.

## Integration Points
`fuzz.rs` invokes this reducer for runtime mismatches and for explicit `fuzz --reduce <path>`. The reducer is tightly coupled to the fuzz oracle because every transformation is accepted only if the differential failure still reproduces.

## Risks
The reducer uses textual heuristics rather than a Rust parser, so rustlantis format changes can invalidate assumptions. Several passes index neighboring lines and depend on specific block structure; malformed input can panic. Some comments document intentionally incomplete cases, such as not removing the last MIR function. Reductions that preserve the old GCC output but change LLVM behavior are filtered by caching logic, but only under the assumptions encoded in `test_cached`.

## Test/Build Signals
Valid reducers print `Reduced ...` messages and produce `.rs.<stage>` files. An initial assertion failure means the input is not a valid reproducer. Compiler failures from generated reduced files cause rejected transformations rather than accepted reductions.
