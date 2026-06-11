# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_file_encoding.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_file_encoding.yaml`
Purpose: negative test for wrong forms on file/line attributes and aggregate error counting. It mixes `DW_FORM_strp` and `DW_FORM_sdata` on `DW_AT_decl_file`, `DW_AT_call_file`, `DW_AT_decl_line`, and `DW_AT_call_line` across multiple DIE kinds; integration is verifier form-policy checking plus aggregated summaries, and the study point is that it separates encoding errors from index-range errors even when both arise on nearby attributes.
