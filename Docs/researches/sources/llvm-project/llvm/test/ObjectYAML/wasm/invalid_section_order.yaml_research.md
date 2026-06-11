# Research: sources/llvm-project/llvm/test/ObjectYAML/wasm/invalid_section_order.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/wasm/invalid_section_order.yaml`
Purpose: parser-side validation that core WASM sections must appear in canonical order. Important configuration deliberately places `CODE` before `FUNCTION`. Risk: accepting structurally invalid modules due to lax ordering checks.
