# Research: sources/lttng-tools/tests/utils/xml-utils/pretty_xml.cpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/xml-utils/pretty_xml.cpp`
**Purpose:** pretty-printer for XML read from stdin. **Key symbols:** `global_parser_context`, parser/doc `unique_ptr`s, and `xmlDocFormatDump(stdout, doc.get(), 1)`. **Deps/integration:** used by shell tests to normalize MI XML before diffing. **Risks/study:** very small and clean; main failure mode is invalid XML input on stdin.
