# Research: sources/nasm/asm/preproc.h

## Purpose

`preproc.h` is the narrow public header for the NASM preprocessor implementation in `preproc.c`. It exposes directive lookup tables, directive token hash functions, and a path-aware input/include file opener. Most preprocessor lifecycle APIs are intentionally not declared here; this header is focused on directive tokenization support and include-file reopening.

## Important APIs and Data Structures

- `pp_directives[]` is an extern array of directive-name strings indexed by `enum preproc_token`.
- `pp_directives_len[]` is an extern array of directive-name lengths aligned with `pp_directives[]`.
- `pp_token_hash(const char *token)` maps NASM-style preprocessor directive text to an `enum preproc_token`.
- `pp_tasm_token_hash(const char *token)` maps TASM-compatible directive text to an `enum preproc_token`.
- `pp_input_fopen(const char *filename, enum file_flags mode)` opens an include or input file using the preprocessor include path and returns a `FILE *`, or `NULL` on failure.
- The header includes `nasmlib.h` for common NASM declarations, `FILE`, and `enum file_flags`, and `pptok.h` for `enum preproc_token` and directive token constants.

## Control Flow

Consumers include this header when they need to classify directive text or reopen source/include files through the same path rules as the preprocessor. In `preproc.c`, directive recognition flows through `pp_token_hash()` for `%`-prefixed NASM directives and `pp_tasm_token_hash()` for TASM-mode bare directives. The exported arrays provide reverse mapping from directive tokens to textual names for diagnostics, listing/debug output, and generated macro-function naming.

`pp_input_fopen()` is implemented in `preproc.c` as a wrapper around the internal include opener. It performs include-path-aware opening without reporting a fatal error, making it suitable for modules that already have a source filename and need to read it again.

## Dependencies

The header depends only on `nasmlib.h` and `pptok.h`. Through those includes it relies on the project definitions for file flags, preprocessor token enums, standard integer types, and `FILE` visibility.

The declared arrays and hash functions are not defined in this header. They must be generated or provided elsewhere in the NASM build so that `preproc.c` and other consumers can link successfully.

## Integration Points

- `preproc.c` includes this header and uses `pp_token_hash()`, `pp_tasm_token_hash()`, and `pp_directives[]` throughout directive dispatch, condition handling, diagnostics, and magic macro setup.
- Other modules can use `pp_input_fopen()` when they need preprocessor-consistent include path behavior rather than direct `fopen()` semantics.
- `pptok.h` ties this header to the generated preprocessor token namespace, which must stay synchronized with `pp_directives[]` and the hash functions.

## Risks

The declarations assume that directive enum values, directive arrays, array lengths, and hash outputs remain synchronized. If generated token tables drift from `pptok.h`, directive lookup, diagnostics, and function-style directive handling can misclassify tokens.

`pp_input_fopen()` exposes include-path behavior without exposing the internal include cache. Callers must still close the returned `FILE *` and must not assume diagnostics or dependency-list side effects beyond the implementation contract.

Because this header is small, adding broad preprocessor lifecycle declarations here would widen coupling. The current shape keeps most stateful preprocessing APIs private to their existing declaration site.

## Test and Build Signals

Build signals include successful inclusion from `preproc.c` and any other consumer with no missing definitions for `enum preproc_token`, `enum file_flags`, `FILE`, `pp_directives`, `pp_directives_len`, `pp_token_hash()`, `pp_tasm_token_hash()`, and `pp_input_fopen()`.

Runtime signals include correct recognition of NASM directives, correct TASM-mode directive hashing when enabled by options, stable directive names in diagnostics/listings, and successful include-path-aware reopening through `pp_input_fopen()` for existing source/include files while returning `NULL` for missing optional files.
