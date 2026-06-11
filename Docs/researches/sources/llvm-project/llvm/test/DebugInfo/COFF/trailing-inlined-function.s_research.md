# Research: sources/llvm-project/llvm/test/DebugInfo/COFF/trailing-inlined-function.s

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/COFF/trailing-inlined-function.s`
Large handcrafted Windows COFF/CodeView assembly validating inline site records and line tables when inlined failure blocks are sunk after the main return path. Important symbols are `.cv_inline_site_id`, `.cv_inline_linetable`, and the hand-authored `.debug$S` / `.debug$T` subsections; integration is `llvm-readobj --codeview`. Main risk is brittleness: offsets, lengths, and subsection ordering are tightly coupled to the encoded object layout.
