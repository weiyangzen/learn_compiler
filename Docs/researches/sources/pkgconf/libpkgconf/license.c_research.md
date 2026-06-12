# Research: sources/pkgconf/libpkgconf/license.c

## Purpose
`license.c` parses, stores, copies, frees, and renders package `License:` metadata as sanitized SPDX-like expression fragments.

## Important APIs/data structures
Exports include `pkgconf_license_copy_list`, `pkgconf_license_free`, `pkgconf_license_insert`, `pkgconf_license_evaluate_str`, `pkgconf_license_evaluate`, and `pkgconf_license_render`. `pkgconf_license_t` nodes store a token type (`EXPRESSION`, `AND`, `OR`, `WITH`, bracket open/close, or unknown) and token data.

## Control flow
`pkgconf_license_evaluate` first evaluates variables against the package variable list, then calls `pkgconf_license_evaluate_str`. String evaluation tokenizes with `pkgconf_argv_split`, inserts an implicit `AND` before additional `License:` fields, sanitizes allowed characters, classifies operators and parentheses, and appends nodes. Rendering walks the list, appends token data, and suppresses spaces around parentheses where appropriate.

## Dependencies
The module depends on argv splitting, bytecode evaluation, buffers, list helpers, package variable lists, and `pkgconf_error` for allocation failure reporting.

## Integration points
`pkg.c` dispatches `License` fields to this evaluator during `.pc` parsing. Package free logic calls `pkgconf_license_free`, and copy logic in package/graph contexts can duplicate license lists through `pkgconf_license_copy_list`.

## Risks
The parser is token-based rather than a full SPDX grammar validator, so syntactically invalid expressions may still be represented. Sanitization removes unsupported characters silently. The closing-parenthesis branch mutates `argv[i]`, which is safe for split-owned storage but important if tokenization behavior changes.

## Test/build signals
Tests should cover single and repeated `License:` fields, `AND`/`OR`/`WITH`, parenthesized tokens with attached license text, variable expansion, invalid characters, empty sanitized tokens, render round trips, and list free/copy under sanitizers.
