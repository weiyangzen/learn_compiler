# Research: sources/llvm-project/polly/lib/External/isl/extract_key.c

## Purpose
This template-like helper reads YAML/mapping keys from an isl stream and converts them to an includer-defined enum.

## Important APIs/data structures
It expects macros/types `KEY`, `KEY_ERROR`, `KEY_END`, `KEY_STR`, `KEY_EXTRACT`, and `KEY_GET`. It uses `isl_stream`, `isl_token`, token string helpers, and isl error reporting.

## Control flow
`KEY_EXTRACT` checks that a token has a string, copies the token text, scans `KEY_STR` for a matching entry, frees the copied name, and reports an invalid-key error if no enum matches. `KEY_GET` reads the next token from the stream, extracts the enum key, frees the token, and returns the result.

## Dependencies
It depends on isl stream/token internals and string comparison. The includer supplies enum definitions and names.

## Integration points
It is included by isl parsers that need consistent key dispatch for YAML or mapping objects.

## Risks
Macro configuration errors can generate confusing symbols. Unknown keys produce isl errors, so callers must propagate `KEY_ERROR` correctly. The linear scan is fine for small key sets but not optimized.

## Test/build signals
Parser tests should include known keys, unknown keys, non-string tokens, and stream errors. Build signals include successful instantiation for each key enum.
