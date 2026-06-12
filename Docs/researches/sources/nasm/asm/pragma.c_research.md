# Research: sources/nasm/asm/pragma.c

## Purpose

`pragma.c` parses and dispatches NASM `%pragma` directives after the preprocessor converts non-preprocessor pragmas into assembler-level handling. It provides global pragma facilities, delegates output/debug pragmas to the selected backends, supports generic label-mangling output pragmas, and implements `%pragma limit` through the assembler limit API.

## Important APIs/data structures

- `void process_pragma(char *str)` is the public entry point for a naked pragma string. It extracts facility name, operation name, opcode, and tail arguments, then dispatches to global, output, or debug handlers.
- `static struct pragma_facility global_pragmas[]` lists global namespaces: `asm`, `limit`, `list`, `file`, `input`, `output`, `debug`, `ignore`, and `preproc`.
- `struct pragma` carries parsed fields such as `facility_name`, `opname`, `opcode`, `tail`, and the matched facility pointer.
- `call_pragma()` invokes a facility handler if present.
- `search_pragma_list()` implements facility matching, backend default-name promotion, fallback to default handlers, warning conversion for unknown/empty pragmas, and bad-parameter diagnostics.
- Facility handlers include `ignore_pragma()`, `output_pragma()`, `output_pragma_common()`, `debug_pragma()`, and `limit_pragma()`.

## Control flow

`process_pragma()` zeroes a local `struct pragma`, uses `nasm_get_word()` to parse the facility and operation, resolves the operation with `directive_find()`, trims leading/trailing whitespace around the tail while preserving interior spaces, and then searches known namespaces.

Global facilities are checked one at a time so a facility match stops further namespace searching. `search_pragma_list()` copies the pragma, determines whether the pragma's facility name matches either the explicit list name or a backend default name, scans a facility list for a named handler, tries the list's final NULL/default handler if the facility matched but no named operation handled it, and finally tries the default facility handler. Return values are normalized: unknown matched pragmas become warnings/errors, bad parameters become nonfatal errors, and OK/error results pass through.

If no global facility handles the pragma, `process_pragma()` tries `output_pragma()` and then `debug_pragma()` so backend-specific namespace names can be accepted without being global facilities. Unknown namespaces are intentionally ignored for forward compatibility with other backends or future releases.

`output_pragma_common()` handles backend-independent label-mangling directives (`PREFIX`, `GPREFIX`, `SUFFIX`, `GSUFFIX`, `POSTFIX`, `GPOSTFIX`, `LPREFIX`, `LSUFFIX`, `LPOSTFIX`) by calling `set_label_mangle()`. `limit_pragma()` passes the operation name and tail directly to `nasm_set_limit()`.

## Dependencies

This file depends on NASM core headers for strings, character classification, directive enums, diagnostics, output/debug backend globals, listing pragmas, and limit handling. Key external functions and globals include `nasm_get_word`, `nasm_zap_spaces_fwd`, `nasm_isspace`, `nasm_stricmp`, `directive_find`, `nasm_warn`, `nasm_error`, `ofmt`, `dfmt`, `list_pragma`, `set_label_mangle`, and `nasm_set_limit`.

## Integration points

- The preprocessor handles `%pragma preproc` itself and forwards other pragma text to assembler-level handling represented by this file.
- Output backends expose `ofmt->pragmas`; debug backends expose `dfmt->pragmas`. This dispatcher lets backend-specific pragmas use either backend short names or generic `output`/`debug` names.
- Listing integration is through the global `list` facility and `list_pragma`.
- Label mangling pragmas integrate with the labels subsystem through `set_label_mangle()`.
- Limit pragmas integrate with `nasm.c` resource limit state through `nasm_set_limit()`.

## Risks

- Forward compatibility relies on ignoring truly unknown namespaces. Adding broad warnings for unknown facilities could break source intended for another backend or newer NASM.
- Facility matching includes default-name promotion, so backend short names and generic names can overlap. Handler additions must preserve the intended fallback order.
- `process_pragma()` trims only the tail edges and preserves interior whitespace; handlers that expect tokenized arguments must parse the tail themselves.
- Returning `DIRR_UNKNOWN` from a handler has different effects depending on whether the facility matched; handlers should use it only when a pragma can safely fall through to another handler.
- The `preproc` facility is listed as reserved but should not normally reach this file; changes in preprocessor routing could expose it as an unknown/null handler.

## Test/build signals

- Build signals include successful linkage against output/debug backend pragma lists, listing pragma support, directive lookup, label mangling, and limit APIs.
- Runtime tests should cover empty `%pragma`, `%pragma ignore`, `%pragma limit <name> <value>`, generic output label-mangling pragmas, backend-specific output pragmas by backend short name, debug pragmas by debug format name, unknown operation warnings within known facilities, and ignored unknown namespaces.
- Error tests should verify `DIRR_BADPARAM` becomes a nonfatal diagnostic and unknown matched pragmas use the pragma warning classes rather than fatal errors.
