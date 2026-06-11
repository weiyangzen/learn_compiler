# Research: sources/lttng-tools/tests/regression/ust/ust-constructor/test_ust_constructor_cpp_static.py

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/ust-constructor/test_ust_constructor_cpp_static.py`
Purpose: C++ constructor/destructor coverage test for the static archive variant. It includes both common and archive-specific C/C++ expectations.
Study notes: no skip-on-missing-binary, so it assumes the static variant is always built. Risk is again initialization/destruction ordering and compiler/runtime differences.
