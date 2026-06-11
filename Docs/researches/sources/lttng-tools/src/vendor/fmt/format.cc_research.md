# Research: sources/lttng-tools/src/vendor/fmt/format.cc

Source group: `group-007341-adc297fb395e`
Grouped report: `Docs/researches/groups/group-007341-adc297fb395e_research.md`

## `sources/lttng-tools/src/vendor/fmt/format.cc`
Purpose: compiled implementation unit that pulls in `format-inl.h` and emits selected explicit template instantiations for exported/runtime-used pieces.

Important symbols/configuration:
Explicit instantiations for `dragonbox::to_decimal(float)` and `dragonbox::to_decimal(double)`.
When `FMT_STATIC_THOUSANDS_SEPARATOR` is not set, explicitly instantiates `locale_ref` construction/get for `std::locale`.
Explicit char/wchar_t instantiations for `thousands_sep_impl`, `decimal_point_impl`, and `buffer<...>::append`.
Explicitly instantiates `vformat_to(buffer<char>&, string_view, vformat_args<>::type, locale_ref)`.

Dependencies:
Entirely depends on `format-inl.h` for definitions and on the template bodies in that header.

Integration role:
This file is the ABI/materialization point for selected templates so downstream users do not instantiate everything themselves. It helps centralize code generation for common character types and float conversion logic.

Risks:
The exported ABI depends on exactly which explicit instantiations are present here; changing this set can affect code size, linkage, and symbol availability.
Locale-related instantiations are conditional on `FMT_STATIC_THOUSANDS_SEPARATOR`, so build flags alter binary surface and behavior.

Study notes:
This is the clearest file for identifying what the vendored library expects to precompile and expose at link time.
Pair it with `format-inl.h` to distinguish declaration-heavy inline implementation from the concrete emitted instantiations.
