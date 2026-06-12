# Research: sources/rust/src/tools/coverage-dump/src/prf_names.rs

## Purpose

Scans LLVM profile-name records and builds a map from truncated MD5 name hashes to demangled function names.

## Important APIs/Data Structures

`make_function_names_table` is the entry point. Internal helpers extract the `@__llvm_prf_nm` payload and demangle raw symbol bytes with `rustc_demangle`, falling back to a tagged raw name on failure.

## Control Flow

The function filters matching IR lines, unescapes payloads, reads one compressed-or-uncompressed chunk, splits symbol names on byte `0x01`, hashes each raw name, demangles it, and inserts it into a `HashMap<u64, String>`.

## Dependencies

Depends on `regex`, `rustc_demangle`, `truncated_md5`, `unescape_llvm_string_contents`, and `Parser::read_chunk_to_uncompressed_bytes`.

## Integration Points

Its output feeds `covfun::dump_covfun_mappings`, which resolves covfun `name_hash` fields to stable textual names.

## Risks

The payload regex matches one expected global name and textual layout. Hash collisions overwrite entries. Non-UTF-8 symbol bytes are treated as errors, although comments expect ASCII in practice.

## Test/Build Signals

Integration tests should reveal unknown function names in dumps when profile-name decoding or hashing breaks. Demangle mode in `main.rs` exercises the same demangler crate separately.
