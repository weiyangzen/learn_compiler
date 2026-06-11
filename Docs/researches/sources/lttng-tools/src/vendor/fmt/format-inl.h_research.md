# Research: sources/lttng-tools/src/vendor/fmt/format-inl.h

Source group: `group-007341-adc297fb395e`
Grouped report: `Docs/researches/groups/group-007341-adc297fb395e_research.md`

## `sources/lttng-tools/src/vendor/fmt/format-inl.h`
Purpose: large inline implementation body for core `{fmt}` runtime behavior. It contains error handling, locale-aware numeric formatting helpers, float-to-decimal conversion, UTF-8/UTF-16 conversion, buffered printing, platform console handling, and Unicode printable classification.

Important symbols/configuration:
Error/reporting path: `assert_fail`, `format_error_code`, `report_error`, `fwrite_fully`, `format_system_error`, `report_system_error`, `vformat`.
Locale path: `locale_ref` methods, `thousands_sep_impl`, `decimal_point_impl`, `write_loc`, `format_facet`.
Float formatting path: `detail::dragonbox` namespace with `cache_accessor<float>`, `cache_accessor<double>`, cached power tables, `remove_trailing_zeros`, `shorter_interval_case`, and `to_decimal`.
Formatting specialization: `formatter<detail::bigint>`.
Encoding/path printing: `utf8_to_utf16`, `write_console`, `print`, `vprint_buffered`, `vprint`, `vprintln`.
File-buffer internals: `file_base`, `glibc_file`, `apple_file`, `fallback_file`, `file_print_buffer`, `has_flockfile`, `get_file`.
Unicode classification: generated `is_printable(uint32_t)` tables and helpers.
Configuration switches include `FMT_STATIC_THOUSANDS_SEPARATOR`, `_WIN32`, `FMT_USE_WRITE_CONSOLE`, `FMT_USE_FALLBACK_FILE`, and `FMT_MODULE`.

Dependencies:
Includes `format.h`; relies on fmt core abstractions like `buffer`, `appender`, `memory_buffer`, `format_args`, `format_specs`, `loc_value`, `basic_fp`, `uint128_fallback`, and many numeric utilities/macros.
Uses substantial libc/platform internals, including private-ish `FILE` structure fields on glibc and Apple libc.

Integration role:
This is the main implementation payload behind the public API. `format.cc` later provides explicit instantiations for pieces declared here. It also supplies OS-facing print behavior and numeric conversion machinery that strongly affects output correctness and performance.

Risks:
ABI and portability sensitivity are high around `glibc_file`/`apple_file`, which access libc-specific `FILE` internals; the fallback path exists precisely because those layouts are nonportable.
Dragonbox tables and arithmetic are performance-critical and correctness-critical; even small edits can silently break float rendering.
Windows console output has divergent Unicode/non-Unicode paths, so behavior can differ across terminal types.
The generated `is_printable` tables are opaque and hard to audit manually; regeneration provenance matters.

Study notes:
Split study into subsystems: error/locale, Dragonbox float conversion, file/console printing, Unicode helpers.
For floating-point behavior, the key entry is `dragonbox::to_decimal`; most of the surrounding tables exist to support that one conversion path.
For I/O behavior, compare `vprint_buffered` and `vprint` to see when the library bypasses direct `FILE` buffering optimizations.
