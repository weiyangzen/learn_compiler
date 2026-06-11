# Research: sources/llvm-project/llvm/test/tools/yaml2obj/XCOFF/string-table.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/XCOFF/string-table.yaml`
Purpose: deep coverage of XCOFF string-table customization via `ContentSize`, `Length`, `Strings`, and `RawContent`, including override/partial-override of default symbol-name content and mutual exclusion with `RawContent`. Integration is `llvm-readobj --string-table` and `od`; study points are that `Length` can intentionally disagree with actual content semantics, while `RawContent` bypasses higher-level string construction almost entirely.
