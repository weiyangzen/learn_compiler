# Research: sources/lttng-tools/src/vendor/fmt/std.h

Source group: `group-007343-8ece0a7fd478`
Grouped report: `Docs/researches/groups/group-007343-8ece0a7fd478_research.md`

## `sources/lttng-tools/src/vendor/fmt/std.h`
- Purpose: extends vendored `fmt` with `formatter<>` specializations for standard-library types including `std::filesystem::path`, `std::bitset`, `std::thread::id`, `std::optional`, `std::expected`, `std::source_location`, `std::variant`, `std::error_code`, exceptions, atomic types, and `std::complex`.
- Important symbols/config: feature gates use `FMT_CPLUSPLUS`, `FMT_HAS_INCLUDE`, `FMT_CPP_LIB_FILESYSTEM`, `FMT_CPP_LIB_VARIANT`, `FMT_USE_RTTI`, and `__cpp_lib_*`; notable helpers are `detail::get_path_string`, `write_escaped_path`, `write_escaped_alternative`, `write_demangled_name`, and wrapper class `fmt::path`.
- Dependencies/integration/risk: tightly coupled to internal `fmt` APIs from `format.h`/`ostream.h` and libc++/libstdc++ feature macros; behavior changes with platform RTTI/demangling and library availability, so portability and output stability are the main study points.
