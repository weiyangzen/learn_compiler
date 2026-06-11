# Research: sources/lttng-tools/tests/utils/testapp/test_class.cpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/test_class.cpp`
**Purpose:** simple C++ class implementation used by C++ ELF/userspace-probe tests. **Key symbols:** constructor initializes `test_member = 1`; `test_method()` increments it. **Deps/integration:** paired with `test_class.hpp` and called from `userspace-probe-elf-cxx-binary.cpp`. **Risks/study:** behavior is intentionally minimal; probe tests care about symbol/method presence.
