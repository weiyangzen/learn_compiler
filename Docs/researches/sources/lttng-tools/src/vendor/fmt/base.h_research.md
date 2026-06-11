# Research: sources/lttng-tools/src/vendor/fmt/base.h

Source group: `group-007340-0deaf8b79f1f`
Grouped report: `Docs/researches/groups/group-007340-0deaf8b79f1f_research.md`

## `sources/lttng-tools/src/vendor/fmt/base.h`
Purpose: Core `fmt` infrastructure for char/UTF-8 formatting: feature detection, type mapping, argument erasure, parse context, format-string checking, output buffers, and top-level formatting/printing APIs.

Important symbols/configuration:
- Version/config macros: `FMT_VERSION 110002`, compiler/library detection, `FMT_USE_CONSTEXPR`, `FMT_USE_CONSTEVAL`, `FMT_EXCEPTIONS`, `FMT_API`, `FMT_HEADER_ONLY`, `FMT_UNICODE`.
- Namespace/versioning: `fmt::v11`.
- Core public types: `basic_string_view`, `basic_format_parse_context`, `basic_format_arg`, `basic_format_args`, `context`, `formatter`, `format_string`, `format_args`.
- Internal engines:
  - `detail::arg_mapper` maps user types into supported formatting categories.
  - `detail::value<Context>` is the union-backed erased storage.
  - `detail::format_arg_store` packs arguments and named-arg metadata.
  - `detail::parse_format_string` and `parse_format_specs` implement format grammar parsing and compile-time validation.
  - Buffer abstractions (`buffer`, `iterator_buffer`, `counting_buffer`) underpin output without hard dependency on iostreams.
- Public APIs here include `format_to`, `format_to_n`, `formatted_size`, `print`, `println`, and `make_format_args`.

Dependencies:
- Standard headers for types, C strings, FILE I/O, traits, and optional compiler builtins.
- Other fmt headers depend on this as the foundational layer.

Integration role:
- This is the ABI and metaprogramming center of the vendored fmt library.
- Other headers (`args.h`, `chrono.h`, `color.h`) extend this machinery with specialized formatters and utilities.

Risks:
- Very macro- and compiler-feature-heavy; behavior can vary significantly with toolchain, language mode, exceptions, RTTI, visibility, and Unicode flags.
- Many APIs rely on subtle lifetime rules: `make_format_args` stores references, not owned copies.
- Named-argument lookup in `basic_format_args::get_id` is linear.
- Compile-time format checking depends on modern C++ support; some named-arg checks degrade when C++20 nontype template args are unavailable.

Study notes:
- The most useful reading path is: `basic_format_string` -> `make_format_args` -> `basic_format_args` -> `detail::vformat_to`.
- `detail::arg_mapper` and `mapped_type_constant` explain most “why does this type format / not format?” questions.
- Output performance work is concentrated in the buffer and packed-argument machinery.
