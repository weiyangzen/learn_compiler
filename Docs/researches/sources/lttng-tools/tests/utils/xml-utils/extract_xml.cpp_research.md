# Research: sources/lttng-tools/tests/utils/xml-utils/extract_xml.cpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/xml-utils/extract_xml.cpp`
**Purpose:** CLI utility that evaluates an XPath against an XML file and prints matching node content, optionally with node names or existence-only semantics. **Key symbols/config:** `print_xpath_nodes`, `register_lttng_namespace`, `extract_xpath`, flags `-v` and `-e`, and `DEFAULT_LTTNG_MI_NAMESPACE`. **Deps/integration:** uses libxml parser and XPath APIs plus LTTng’s MI namespace constant; supports test scripts through `utils.sh`’s `XML_EXTRACT`. **Risks/study:** it manually calls `xmlInitParser/xmlCleanupParser` instead of using the RAII helper, and it rejects namespace declaration nodes outright while still registering the LTTng namespace for XPath evaluation.
