# Research: sources/rust/compiler/rustc_codegen_gcc/build_system/src/fuzz/reduce.rs

## Purpose

`reduce.rs` implements a reducer for Rustlantis-generated reproducer files used by the `rustc_codegen_gcc` fuzz workflow. It repeatedly rewrites MIR-like Rust source text and keeps only transformations that still reproduce the expected failing result.

## Important APIs and Data Structures

- `reduce(path)` is the entry point and orchestrates all reduction passes.
- `save_reduction()` writes stage snapshots with extensions like `.rs.remove_fn_calls`.
- `test_reduction()` writes a `.rs_reduced` candidate and delegates to `super::test_cached`.
- Reduction passes include `remove_dump_var`, `remove_fn_calls`, `remove_fns`, `remove_dup_assign`, `match_to_goto`, `block_abort`, `remove_block`, and `linearize_cf`.
- `ResultCache` comes from the parent fuzz module and caches stable test outcomes after dump-variable removal.

## Control Flow

The reducer reads the target file into a `Vec<String>` preserving newlines, runs an uncached `remove_dump_var`, then validates and fills a cache. It then attempts function-call replacement, unused function removal, duplicate assignment removal, match-to-goto conversion, aborting whole basic blocks, deleting small unreachable blocks, and linearizing goto-to-next-block control flow. Each pass clones the candidate file, applies a textual rewrite, runs the fuzzer predicate, and commits the rewrite only when the reduced candidate still fails as required.

## Dependencies

This file depends on `std::fs`, `std::io::Write`, `Path`/`PathBuf`, and the fuzz module's `ResultCache` plus `test_cached`. The input format dependency is stronger than the Rust type system: these passes assume Rustlantis-style custom-MIR formatting, basic-block labels beginning with `bb`, `Call(...)`, `Goto(...)`, `dump_var`, and match arm layouts.

## Integration Points

`reduce()` is called from the build-system fuzz command. Candidate validity is defined by the parent fuzz harness, not by the reducer itself. Stage snapshot files provide integration with manual debugging and external reducers such as `cvise` by preserving intermediate reductions.

## Risks

Most transformations are ad hoc text rewrites over source lines. Small formatting changes in Rustlantis output can break detection or cause panics, especially indexing around `index + 1`, `block_starts - 2`, and assumptions about match body length. Some passes rely on semantic claims that are checked by rerunning the reproducer, so an unsound test predicate can bless an invalid reduction. The function-removal pass cannot remove the final function before `main`.

## Test and Build Signals

Useful signals are a successful `build_system fuzz ... reduce` run, preservation of the original failure after every committed pass, generated `.rs.<stage>` snapshots, and no panic while processing real Rustlantis reproducers. Build coverage also requires the parent fuzz module to compile because this file uses private `super` APIs.
