# Research: sources/lttng-tools/src/vendor/fmt/printf.h

Source group: `group-007342-8318c2ad0190`
Grouped report: `Docs/researches/groups/group-007342-8318c2ad0190_research.md`

## `sources/lttng-tools/src/vendor/fmt/printf.h`
- Implements a legacy `printf`-style formatting frontend over the core `{fmt}` argument/type system. It parses `%` format strings and maps them into `format_specs` plus `{fmt}` write paths instead of delegating to libc `printf`.
- Core types/symbols: `printf_formatter`, `basic_printf_context`, `printf_context`/`wprintf_context`, `printf_args`, `make_printf_args`, `vsprintf`, `sprintf`, `vfprintf`, `fprintf`, and `printf`. The heavy lifting lives in `detail::vprintf`.
- Important parsing/conversion helpers: `int_checker`, `printf_precision_handler`, `is_zero_int`, `arg_converter`, `convert_arg`, `char_converter`, `get_cstring`, `printf_width_handler`, `printf_arg_formatter`, `parse_flags`, `parse_header`, and `parse_printf_presentation_type`.
- The parser supports positional args (`n$`), `*` width/precision, length modifiers (`hh`, `h`, `l`, `ll`, `j`, `z`, `t`, `L`), alternate forms, zero-fill, and type normalization. It rewrites arguments into the right intermediate types before handing them to `detail::write`.
- Integration role: bridges older `printf` call sites into the newer formatting backend without depending on libc formatting behavior. It reuses `format_specs`, `presentation_type`, `basic_format_arg`, and the standard `{fmt}` string/integer/float/pointer writers.
- ABI/binary relevance: mostly header-only templates and inline functions, so compile-time config and template instantiations dominate. Semantics differ intentionally from system `printf` in some UB-adjacent cases, which matters for migration compatibility.
- Risks: format compatibility is partial, not byte-for-byte libc emulation; null string/pointer handling is explicitly substituted with `(null)`/`(nil)`; dynamic width/precision and length-modifier conversion logic are correctness hotspots; mixed positional/non-positional misuse will fail through parser checks.
- Study notes: start at `detail::vprintf`. The main loop is: scan text -> parse `%` header/flags/width/precision/length/type -> convert arg -> dispatch through `printf_arg_formatter`. The interesting part is how old `%` semantics are translated into `format_specs` rather than reimplemented from scratch.
