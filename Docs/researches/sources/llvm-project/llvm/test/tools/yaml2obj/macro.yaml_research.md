# Research: sources/llvm-project/llvm/test/tools/yaml2obj/macro.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/macro.yaml`
Purpose: covers `-D` macro substitution in yaml2obj input, including empty replacements, CLI syntax errors, duplicate-definition rejection, non-recursive expansion, unterminated `[[...` handling, and YAML-side default values like `[[FOO=foo]]`. Integration uses `llvm-nm` and text diffs; study note: macro expansion is intentionally single-pass and lexical.
