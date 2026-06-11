# Research: sources/lttng-tools/tests/utils/testapp/userspace-probe-elf-binary.c

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/userspace-probe-elf-binary.c`
**Purpose:** small ELF binary exposing probe-targetable function symbols and calling an exported shared-library symbol. **Key symbols:** global `volatile int not_a_function`, `test_function()` marked `noinline` and `no_profile_instrument_function`, call to `dynamic_symbol(42)`. **Deps/integration:** consumes `libdynsym.h`; designed for userspace ELF probe attachment rather than tracing logic itself. **Risks/study:** the global is intentionally not a function, useful when testing symbol selection/validation.
