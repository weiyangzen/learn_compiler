# Research: sources/lttng-tools/tests/utils/xml-utils/common.hpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/xml-utils/common.hpp`
**Purpose:** small C++ RAII layer around libxml parser/document lifetime. **Key symbols:** `parser_ctx_uptr`, `doc_uptr`, and `global_parser_context` that calls `xmlInitParser()`/`xmlCleanupParser()`. **Deps/integration:** shared by `pretty_xml.cpp` and included by `extract_xml.cpp`; depends on `common/make-unique-wrapper.hpp` for deleter generation. **Risks/study:** comment states only one `global_parser_context` should exist per process, which matters when composing further libxml utilities.
