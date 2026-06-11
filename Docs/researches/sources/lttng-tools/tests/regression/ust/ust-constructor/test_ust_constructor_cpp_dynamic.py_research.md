# Research: sources/lttng-tools/tests/regression/ust/ust-constructor/test_ust_constructor_cpp_dynamic.py

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/ust-constructor/test_ust_constructor_cpp_dynamic.py`
Purpose: C++ constructor/destructor coverage test for the shared-object variant. It layers common C, common C++, and shared-object-specific expected events.
Study notes: same capture/validate flow as the other constructor tests; some expected events may be skipped later based on heap compound-literal detection. Risk is extra sensitivity to C++ static initialization order.
