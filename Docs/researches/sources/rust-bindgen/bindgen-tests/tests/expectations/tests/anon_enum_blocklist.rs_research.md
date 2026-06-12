# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/anon_enum_blocklist.rs

## Purpose
This snapshot verifies anonymous enum handling when some enum values are blocklisted, leaving only allowed constants.

## Important APIs/data structures
The generated public constants are `FLAG_Z` and `FLAG_W`, both typed as `_bindgen_ty_2`. `_bindgen_ty_2` is an alias to `std::os::raw::c_uint`.

## Control flow
There is no control flow.

## Dependencies
The file depends only on `std::os::raw::c_uint`.

## Integration points
It integrates with bindgen's blocklist tests for anonymous enum constants and generated fallback type aliases.

## Risks
Incorrect filtering could leak blocklisted constants or remove allowed ones. Alias numbering (`_bindgen_ty_2`) is generated and may be sensitive to surrounding declarations.

## Test/build signals
The file compiles as a constants-only binding. Snapshot comparison validates that only `FLAG_Z`, `FLAG_W`, and their shared alias remain.
