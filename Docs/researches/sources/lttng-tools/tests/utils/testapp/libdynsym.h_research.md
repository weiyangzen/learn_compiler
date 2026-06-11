# Research: sources/lttng-tools/tests/utils/testapp/libdynsym.h

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/libdynsym.h`
**Purpose:** exported declaration for the ELF symbol test helper. **Key symbols:** `LTTNG_EXPORT` and `__attribute__((no_profile_instrument_function))` on `dynamic_symbol`. **Deps/integration:** ensures the symbol is visible and not distorted by profiler instrumentation. **Risks/study:** good reference for how the test suite marks probe-target functions to keep symbol tables predictable.
