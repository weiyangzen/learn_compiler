# Research: sources/newlib-cygwin/newlib/libc/iconv/lib/conv.h

## Purpose
Defines the generic conversion abstraction used by iconv. It separates public descriptor management from concrete null and UCS-based conversion implementations.

## Important APIs/data structures
Defines `ICONV_DONT_SAVE_BIT` and `ICONV_FAIL_BIT`, `iconv_conversion_handlers_t`, and `iconv_conversion_t`. The handler table contains `open`, `close`, `convert`, `get_state`, `set_state`, `get_mb_cur_max`, and `is_stateful`. It declares `_iconv_ucs_conversion_handlers` and `_iconv_null_conversion_handlers`.

## Control flow
The header itself has no execution, but it fixes the dispatch protocol used by `iconv.c`: open creates conversion data, convert processes buffers under optional flags, state functions support locale/NLS, and close releases resources.

## Dependencies
Depends on `_ansi.h`, `reent.h`, `sys/types.h`, and `wchar.h`. It also assumes `mbstate_t` layout and reentrant errno conventions from newlib.

## Integration points
`iconv.c`, `ucsconv.c`, `nullconv.c`, and `iconvnls.c` all share this interface. NLS helpers depend on the state and maximum-length callbacks in this structure.

## Risks
The handler identity check in `iconv.c` compares handler-table addresses, so any alternative implementation must use the declared singleton tables or update validation. The `convert` flag semantics are compact but non-obvious and must be kept aligned with `iconvnls.c`.

## Test/build signals
Compile checks should ensure all concrete handler tables initialize every field in the declared order. Behavioral tests should exercise normal conversion, no-save conversion, fail-on-unmappable conversion, and state reset paths.
