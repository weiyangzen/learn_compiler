# Research: sources/rust/library/stdarch/crates/intrinsic-test/missing_x86.txt

## Purpose

`missing_x86.txt` is the x86 skip list for generated intrinsic comparison tests.

## Important APIs/Data Structures

The file is grouped by rationale: similar names, absent from Clang/Rust, SDE `XGETBV` limitations, undefined top bits for casts, a Clang bug, and release-mode rounding errors. Entries include `_bswap64`, `_xgetbv`, cast intrinsics, popcnt aliases, and masked FMA forms.

## Control Flow

The common CLI parser reads this file via `--skip`, discards comment lines, and `X86ArchitectureTest::create` filters out matching XML-derived intrinsic names before generation.

## Dependencies

Dependencies are x86 XML intrinsic names and the shared CLI skip mechanism.

## Integration Points

It integrates with x86 `intrinsic-test` runs to avoid known untestable or semantically unstable cases in generated Rust/C comparisons.

## Risks

Risks include skipping fixed bugs indefinitely, failing to model undefined-lane comparisons more precisely, and divergence from the current Intel XML or stdarch public API.

## Test/Build Signals

Test/build signals are cleaner generated x86 test builds with this skip list, especially no known SDE, Clang, or release-rounding failures from listed entries.
