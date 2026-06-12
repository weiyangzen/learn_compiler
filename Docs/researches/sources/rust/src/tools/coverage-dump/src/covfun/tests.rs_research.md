# Research: sources/rust/src/tools/coverage-dump/src/covfun/tests.rs

## Purpose

Provides focused tests for parsing textual LLVM `__covrec` function coverage records into `CovfunLineData`.

## Important APIs/Data Structures

`as_u64` documents the signed-to-unsigned conversion used for LLVM IR integer text. `parse_covfun_line_data` defines fixture cases copied from coverage IR outputs with expected usage flag, name hash, filenames hash, and raw payload bytes.

## Control Flow

The test iterates fixed IR lines, calls `parse_covfun_line`, maps errors to strings for comparison, and asserts exact equality against expected parsed structures.

## Dependencies

Depends on the parent module's private `CovfunLineData` and `parse_covfun_line`. Fixtures depend on LLVM IR formatting produced by existing coverage tests.

## Integration Points

Protects the `covfun` parser used by the coverage-dump CLI. It is a regression net for signed hash handling and escape decoding that downstream dump output relies on.

## Risks

Coverage is intentionally narrow: it does not exercise full payload decoding, gap regions, expressions, or malformed inputs. If LLVM IR syntax changes, the fixtures and parser may need coordinated updates.

## Test/Build Signals

`cargo test` for the coverage-dump crate should run these tests. Failures point to regex drift, escape decoding regressions, or hash signedness mistakes.
