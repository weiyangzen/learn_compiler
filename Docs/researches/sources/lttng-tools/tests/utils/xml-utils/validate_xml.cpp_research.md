# Research: sources/lttng-tools/tests/utils/xml-utils/validate_xml.cpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/xml-utils/validate_xml.cpp`
**Purpose:** validates an XML file against an XSD schema. **Key symbols:** `validation_ctx`, `xml_error_handler`, `init_validation_ctx`, `validate_xml`, and command-level return codes. **Deps/integration:** used from `utils.sh` via `MI_VALIDATE_BIN` to assert MI XML correctness; depends on libxml schema APIs and LTTng error constants. **Risks/study:** mixes LTTng negative error codes during setup with local `CMD_ERROR`/`CMD_SUCCESS` at the CLI boundary, so callers mainly get non-zero vs zero semantics.
