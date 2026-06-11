# Research: sources/lttng-tools/tests/utils/testapp/test_class.hpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/test_class.hpp`
**Purpose:** declaration of the simple C++ test class. **Key symbols:** `test_class`, `test_method()` marked `no_profile_instrument_function`, and `volatile int test_member`. **Deps/integration:** used to provide a C++ method symbol target in probe tests. **Risks/study:** `volatile` keeps the member observable and discourages optimization away.
