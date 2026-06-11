# Research: sources/lttng-tools/src/vendor/fmt/compile.h

Source group: `group-007341-adc297fb395e`
Grouped report: `Docs/researches/groups/group-007341-adc297fb395e_research.md`

## `sources/lttng-tools/src/vendor/fmt/compile.h`
Purpose: header-only compile-time format-string compilation layer for vendored `{fmt}`. It turns string literals into typed formatting AST fragments so common formatting paths can avoid runtime parsing.

Important symbols/configuration:
`fmt::compiled_string` is the marker base for compile-time strings.
`FMT_COMPILE(s)` expands to `FMT_STRING_IMPL(..., fmt::compiled_string, explicit)` when `constexpr if` and return type deduction are available, otherwise falls back to `FMT_STRING(s)`.
`detail::compile`, `compile_format_string`, `parse_replacement_field_then_tail`, and `parse_specs` build a constexpr representation from text, fields, named fields, and spec-bearing fields.
Representation nodes include `text`, `code_unit`, `field`, `runtime_named_field`, `spec_field`, and `concat`.
Public compiled-format entrypoints are overloads of `format`, `format_to`, `format_to_n`, `formatted_size`, and `print`.
`FMT_USE_NONTYPE_TEMPLATE_ARGS` enables `_cf` user-defined literals via `udl_compiled_string`.

Dependencies:
Includes `format.h` and relies on many internal fmt types/macros: `basic_string_view`, `formatter`, `compile_parse_context`, `arg_ref`, `named_arg` traits, `format_error`, `memory_buffer`, `counting_iterator`, and `write`.
Requires modern C++ feature macros for the actual compile-time compiler path.

Integration role:
This is the bridge between literal format strings and the normal formatting engine. If compile-time analysis succeeds, formatting dispatches directly to generated node types; if not, it falls back to runtime `fmt::format` / `fmt::format_to`. That preserves compatibility while optimizing known-safe patterns.

Risks:
The code enforces manual vs automatic index consistency with `static_assert`; malformed literals fail at compile time, which is good for safety but can make diagnostics harder in downstream builds.
Named arguments with specs may degrade to `unknown_format()` because type info is unavailable for spec parsing, forcing runtime parsing.
Behavior is highly feature-macro-sensitive, so toolchain differences can silently change from compiled to runtime formatting.

Study notes:
Trace `FMT_COMPILE` -> `detail::compile` -> `compile_format_string` to understand the AST shape.
Pay attention to `runtime_named_field`: it exists specifically because compile-time lookup is not always possible.
The fast path for `"{}"` in `format(const S&, Args&&...)` is a small binary-size/perf special case worth remembering.
