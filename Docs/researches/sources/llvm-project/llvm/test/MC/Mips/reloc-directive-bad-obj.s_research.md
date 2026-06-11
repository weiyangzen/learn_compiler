# Research: sources/llvm-project/llvm/test/MC/Mips/reloc-directive-bad-obj.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/reloc-directive-bad-obj.s`
Object-emission failure test for `.reloc` when the offset expression is a symbol (`foo`, `bar`) instead of a section-relative location. It depends on `llvm-mc -filetype=obj` enforcing stricter relocation-offset rules than plain assembly printing; risk area is accepting symbol-relative offsets and emitting malformed reloc records.
