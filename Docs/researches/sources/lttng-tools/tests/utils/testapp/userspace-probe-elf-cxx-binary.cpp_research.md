# Research: sources/lttng-tools/tests/utils/testapp/userspace-probe-elf-cxx-binary.cpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/userspace-probe-elf-cxx-binary.cpp`
**Purpose:** C++ ELF probe target binary exposing both a free function and a class method. **Key symbols:** `test_cxx_function()`, `test_class my_test_class`, and call to `my_test_class.test_method()`. **Deps/integration:** depends on `test_class.hpp`; complements the C ELF binary by adding C++ symbol naming/method resolution. **Risks/study:** method is marked in the header to avoid profiling instrumentation noise.
