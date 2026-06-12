# Research: sources/rust/src/tools/coverage-dump/src/covfun.rs

## Purpose

Dumps LLVM coverage function records from textual LLVM IR, resolving function names, file tables, coverage counters, expressions, branch mappings, and MCDC mappings into readable output.

## Important APIs/Data Structures

`dump_covfun_mappings` is the public entry point. `CovfunLineData` holds parsed record state. `CovTerm`, `Op`, `MappingKind`, `MappingRegion`, and `ExpressionResolver` model decoded mapping payloads. Extension methods on `Parser` decode simple terms, mapping kinds, and regions.

## Control Flow

The file filters `@__covrec_` lines, parses record hashes and escaped payload bytes, sorts records by resolved name/usage/payload, then walks each payload: file ids, expression operands, per-file mappings, resolved expression displays, and highest physical counter id. Gap regions are identified by the high bit in `end_column`.

## Dependencies

Depends on `anyhow`, `regex`, `itertools`, `LazyLock`, `FilenameTables`, `Parser`, and `unescape_llvm_string_contents`. It expects LLVM coverage mapping payloads to be ULEB128 encoded.

## Integration Points

Called from `coverage-dump` main after `covmap` and `prf_names` build filename and function-name lookup tables. Its output is intended for coverage-run tests and human inspection of rustc coverage instrumentation.

## Risks

The regex deliberately matches variable names rather than section names, so changes in LLVM IR naming or record layout can break parsing. Expression ids are indexed directly into `ExpressionResolver`, so malformed payloads can panic. Mapping kind constants must track LLVM coverage format evolution.

## Test/Build Signals

Unit tests cover covfun line parsing. Build/test signals include coverage-run baselines using this tool, failures decoding new LLVM mapping kinds, and parser `ensure_empty` errors when payload layout changes.
