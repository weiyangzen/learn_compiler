# Research: sources/lttng-tools/tests/utils/testapp/libdynsym.c

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/libdynsym.c`
**Purpose:** tiny shared-library symbol used for userspace ELF symbol/probe tests. **Key symbols:** `dynamic_symbol(int a)` returning `a + a`. **Deps/integration:** pairs with `userspace-probe-elf-binary.c` and exported declaration in `libdynsym.h`. **Risks/study:** intentionally trivial; the point is symbol visibility, not logic.
