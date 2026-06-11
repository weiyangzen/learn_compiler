# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/05-c-tp-after-provider.c

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/05-c-tp-after-provider.c`
**Purpose:** C-side cross-unit test that emits tracepoints from constructor/destructor functions after the provider exists elsewhere. **Key symbols:** `test_constructor5`, `test_destructor5`, `tracepoint(tp, constructor_c_across_units_after_provider)`. **Deps/integration:** only depends on `tp.h`; it is the “consumer” side of the cross-TU/provider-order test. **Risks/study:** assumes probe definitions are linked in another unit; missing provider linkage would fail at build/link time.
