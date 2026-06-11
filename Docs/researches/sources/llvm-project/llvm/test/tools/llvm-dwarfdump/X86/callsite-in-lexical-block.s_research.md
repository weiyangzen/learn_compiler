# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/callsite-in-lexical-block.s

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/callsite-in-lexical-block.s`
Regression test for `llvm-dwarfdump --verify` on a `DW_TAG_call_site` nested under `DW_TAG_lexical_block` instead of directly under a subprogram. The YAML-built ELF contains `callee`, `caller` with `DW_AT_call_all_calls`, a lexical block range, and a child call-site whose `DW_AT_call_origin` points back to `callee`; the expected result is `No errors.`. Its integration role is to guard parent-walking logic in call-site verification against infinite loops. Risk is low, but the test’s value is highly specific to verifier tree traversal.
