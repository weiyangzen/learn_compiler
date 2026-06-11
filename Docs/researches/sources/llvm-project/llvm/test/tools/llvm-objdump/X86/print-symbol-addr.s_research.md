# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/X86/print-symbol-addr.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/print-symbol-addr.s`
Purpose: verifies symbol headings include addresses under `-D`, and omit them under `--no-leading-addr/--no-addresses`, for both i386 and x86_64. Important symbols are `foo`, `bar`, and the `.data` section. Integration role is heading/address formatting policy; risk is minimal but whitespace-sensitive.
