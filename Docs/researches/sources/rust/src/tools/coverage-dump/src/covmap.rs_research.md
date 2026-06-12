# Research: sources/rust/src/tools/coverage-dump/src/covmap.rs

## Purpose

Builds coverage filename lookup tables from LLVM `__llvm_coverage_mapping` records so covfun payload file ids can be resolved to names.

## Important APIs/Data Structures

`FilenameTables` wraps a `HashMap<u64, Vec<String>>` keyed by LLVM's truncated MD5 payload hash. `lookup` resolves a filenames hash and global file id. `CovmapLineData` carries escaped payload bytes from one IR line.

## Control Flow

`make_filename_tables` scans coverage mapping lines, parses the string payload, reads the number of filenames and a compressed-or-uncompressed filename chunk, then decodes each length-prefixed UTF-8 filename. The original payload hash becomes the table key.

## Dependencies

Depends on `regex`, `anyhow`, `truncated_md5`, `unescape_llvm_string_contents`, and `Parser::read_chunk_to_uncompressed_bytes`.

## Integration Points

Feeds `dump_covfun_mappings` with filename resolution. The hash key must match the `filenames_hash` stored in each covfun record.

## Risks

The parser assumes one exact textual coverage mapping form and valid UTF-8 filenames. Duplicate hashes overwrite earlier tables. LLVM format or compression changes can invalidate assumptions.

## Test/Build Signals

Signals come from coverage-dump integration output: unresolved files produce explicit errors, parser leftovers trip `ensure_empty`, and MD5/compression regressions show as filename lookup failures.
