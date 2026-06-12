# Research: sources/rust/src/tools/miri/tests/pass/adjacent-allocs.rs

## Purpose
Creates allocations and raw slices to ensure Miri can handle adjacent allocation addresses without conflating provenance or bounds.

## Important APIs/Data Structures
- Entry points and helpers: `ensure_allocs_can_be_adjacent`, `test1`, `test2`, `main`.
- Local data structures: no substantial custom types; the test primarily uses standard, libc, or crate-provided types.
- Important called APIs: `std/core::ptr::slice_from_raw_parts`.

## Control Flow
`main` drives the scenario by invoking `ensure_allocs_can_be_adjacent`, `test1`, `test2`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result.

## Dependencies
- Test directives: `//@compile-flags: -Zmiri-permissive-provenance -Zmir-enable-passes=-RemoveStorageMarkers`.
- The file is mostly self-contained and relies on the Rust standard/core library plus APIs referenced directly in expressions.

## Integration Points
- This is a Miri pass regression test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.

## Risks
- Permissive provenance is enabled and storage-marker removal is disabled; the key risk is off-by-one reasoning near allocation boundaries.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
